---
title: 3大LLM APIプロトコル徹底比較：Chat Completions・Responses・Anthropic Messagesの構造と設計思想
tags:
  - LLM
  - OpenAI
  - Anthropic
  - API
  - Agent
private: false
updated_at: '2026-12-07T21:29:03+09:00'
id: 598bbbcadfacd27dd839
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![3大LLM APIプロトコル（Chat Completions・Responses・Messages）のデータ構造の違いを比較するイラスト](https://raw.githubusercontent.com/lumichy/Qiita/main/public/llm-api-protocols-chat-responses-messages-2026/cover.jpg)

LLM を組み込んだアプリケーションや AI エージェント、マルチモデル対応の実行基盤（ハーネス）を設計する際、どの API プロトコルを基準にするかは開発効率・拡張性・運用コストを大きく左右します。

OpenAI と Anthropic でトークン集計の基準（内数／外数）が食い違っていたり、会話途中でモデルを切り替えたときにツール呼び出しの ID や思考ブロックの扱いでつまずいたりと、プロトコルごとの設計差は実務でそのまま実装コストに跳ね返ってきます。

いま実務で押さえておくべき主要プロトコルは、大きく次の **3つ** です。

* **OpenAI Chat Completions API** （`/v1/chat/completions`） — 業界で最も広く普及した事実上の共通語
* **[OpenAI Responses API](https://developers.openai.com/api/reference/python/resources/responses)** （`/v1/responses`） — ステートフル運用とマルチステップのエージェント実行を見据えた OpenAI の次世代標準
* **[Anthropic Messages API](https://platform.claude.com/docs/en/api/messages)** （`/v1/messages`） — 厳格なブロック構造とハーネス主導のキャッシュ・推論制御に強い標準規格

この記事では、これら 3 大プロトコルのリクエスト／レスポンス構造、思考プロセスとトークン集計の違い、KV キャッシュ制御、クロスプロトコル変換の勘所までを一気通貫で比較します。さらに後半では、その他の主要プロトコル・人気度・各 LLM プロバイダーの対応状況と選定ガイドまでを整理しました。

---

## 1. 全体像：3大プロトコルの構造と設計思想の違い

まずは 3 つのプロトコルの違いを一覧で俯瞰しておきましょう。

| 比較軸 | OpenAI Chat Completions | OpenAI Responses | Anthropic Messages |
| :--- | :--- | :--- | :--- |
| **エンドポイント** | `POST /v1/chat/completions` | `POST /v1/responses` | `POST /v1/messages` |
| **基本データモデル** | `messages` 配列（4ロール混在） | フラットなアイテム列（`input` / `output`） | `user` / `assistant` 交互＋`content`ブロック配列 |
| **システム指示の配置** | `messages` 内の `system` / `developer` ロール | トップレベルの `instructions` | トップレベルの `system`（文字列または配列） |
| **会話状態の管理思想** | ステートレス（毎回全履歴を送信） | ステートフル（`previous_response_id`）とステートレス両対応 | 基本ステートレス（クライアント側で全履歴を管理） |
| **ツール呼び出し構造** | `assistant.tool_calls` ＋ 独立した `role: "tool"` メッセージ | `function_call` と `function_call_output` が独立アイテム | `assistant` 内に `tool_use`、次の `user` 先頭に `tool_result` |
| **思考プロセス** （推論） | 標準スキーマなし（互換各社が独自フィールドで拡張） | 要約返却が基本。完全引き継ぎは `reasoning.encrypted_content` | 平文の `thinking` ブロック＋改ざん検証用の `signature` |
| **入力トークンの定義** | `prompt_tokens`（キャッシュ分を含む内数） | `input_tokens`（キャッシュ分を含む内数） | `input_tokens`（キャッシュ未命中分のみの外数） |
| **KVキャッシュ制御** | サーバー自動一致（プレフィックス一致） | サーバー自動一致＋`prompt_cache_key` / `previous_response_id` | `cache_control` で境界を明示指定（自動設定も選択可） |

設計思想を一言で言い切るなら、こうなります。

* **Chat Completions** — 互換性が最も広いレガシー共通規格
* **Responses** — サーバー主導のステート管理とフラットなイベント列
* **Anthropic Messages** — クライアント（ハーネス）主導の厳格なブロック構造と精密制御

---

## 2. リクエスト・レスポンス構造の徹底解剖

ここからは、実際の JSON 構造とフィールド設計の差を 3 つ並べて見ていきます。

### 2.1 OpenAI Chat Completions API の構造

Chat Completions API は「チャット履歴の配列（`messages`）を送り、次の1発話（`choices[0].message`）を補完させる」という素直なモデルから出発しました。

* **トップレベル設計**
  * `model` — モデル ID
  * `messages` — `system`（または `developer`）、`user`、`assistant`、`tool` の 4 ロールが並ぶ配列
  * `tools` — `{"type": "function", "function": {...}}` と 1 段ネストした関数定義
* **ツール呼び出しの後付け感**
  * モデルがツールを呼ぶと、`assistant` メッセージ内の `content` は `null`（またはテキスト）になり、別フィールドの `tool_calls` 配列へ呼び出し情報が入ります。
  * ツール実行後は呼び出し 1 件ごとに独立した `role: "tool"` メッセージを作り、`tool_call_id` で紐づけます。
  * ツール結果での画像返却や推論トークンの引き継ぎは初期設計に含まれていなかったため、エージェント用途で拡張しようとすると窮屈さが出やすいのが実情です。

```json
{
  "model": "gpt-4.1-mini",
  "messages": [
    { "role": "developer", "content": "あなたは開発支援アシスタントです。" },
    { "role": "user", "content": "東京の天気を確認してください。" },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [
        {
          "id": "call_weather_01",
          "type": "function",
          "function": {
            "name": "get_weather",
            "arguments": "{\"city\":\"Tokyo\"}"
          }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_weather_01",
      "content": "{\"temp_c\": 14, \"condition\": \"晴れ\"}"
    }
  ]
}
```

### 2.2 OpenAI Responses API の構造

OpenAI Responses API は発想をガラッと変え、会話やエージェントの実行ログを「メッセージの入れ子」ではなく、**時系列に並んだ独立アイテムのフラット配列** として扱います。

* **トップレベル設計**
  * `instructions` — システムプロンプト（履歴配列から分離）
  * `input` — 文字列、またはアイテムオブジェクトの配列
  * `previous_response_id` / `conversation` — サーバー側に保存された過去コンテキストを引き継ぐ識別子
  * `store` — サーバー側へレスポンスを保存するか（`false` で完全ステートレス運用）
  * `include` — 通常返却されない追加データ（`reasoning.encrypted_content` 等）の要求
* **出力配列とツール返却** （`output`）
  * 1 ターン内で「推論 → 発話 → ツール呼び出し」が起きると、`output` 配列に `reasoning`（`rs_...`）、`message`（`output_text`）、`function_call`（`fc_...` と `call_id` の両方を持つ）が並列に並びます。
  * ツール実行後は独立した `function_call_output` アイテムを `input` に追加します。テキストだけでなく画像などのマルチモーダル出力もそのまま返せます。

```json
{
  "model": "gpt-4.1-mini",
  "instructions": "あなたは開発支援アシスタントです。",
  "prompt_cache_key": "workspace-42-session-9",
  "include": ["reasoning.encrypted_content"],
  "input": [
    {
      "role": "user",
      "content": [
        { "type": "input_text", "text": "東京の天気を確認してください。" }
      ]
    },
    {
      "type": "function_call",
      "id": "fc_67e01a",
      "call_id": "call_weather_01",
      "name": "get_weather",
      "arguments": "{\"city\":\"Tokyo\"}"
    },
    {
      "type": "function_call_output",
      "call_id": "call_weather_01",
      "output": "{\"temp_c\": 14, \"condition\": \"晴れ\"}"
    }
  ]
}
```

### 2.3 Anthropic Messages API の構造

Anthropic Messages API は、厳格なターン制の会話モデルと型付きコンテンツブロックを軸にしています。

* **トップレベル設計**
  * `max_tokens` — 最大出力トークン数（必須）
  * `system` — システムプロンプト（キャッシュ境界を置く場合はブロック配列）
  * `messages` — `role` が `user` と `assistant` のみで構成される配列
  * `tools` — ツール定義配列（スキーマキーは `input_schema`）
  * `thinking` — Extended Thinking の有効化設定
* **厳格な配置ルール**
  * 独立した `tool` ロールは存在せず、`user` と `assistant` を交互に並べます。
  * 1 ターンで生成された `thinking`、`text`、`tool_use` は、生成順のまま 1 つの `assistant` メッセージの `content` 配列に入ります。
  * ツール実行結果はすべて `tool_result` ブロックとして直後の `user` メッセージにまとめます。ここが最初のハマりどころで、同じ `user` メッセージ内にユーザーからの追加テキストを含める場合、**`tool_result` は必ず配列の先頭に配置する** 必要があります。順番を逆にするだけで即 400 エラーが返ります。

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 2048,
  "system": [
    {
      "type": "text",
      "text": "あなたは開発支援アシスタントです。",
      "cache_control": { "type": "ephemeral" }
    }
  ],
  "messages": [
    { "role": "user", "content": [{ "type": "text", "text": "東京の天気を確認してください。" }] },
    {
      "role": "assistant",
      "content": [
        {
          "type": "thinking",
          "thinking": "get_weatherツールで東京の最新データを取得しよう。",
          "signature": "EqoBCkYIAxgC..."
        },
        {
          "type": "tool_use",
          "id": "toolu_01A09q90qw90lq917835lq9",
          "name": "get_weather",
          "input": { "city": "Tokyo" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
          "content": "{\"temp_c\": 14, \"condition\": \"晴れ\"}"
        },
        {
          "type": "text",
          "text": "傘が必要かも教えてください。"
        }
      ]
    }
  ]
}
```

---

## 3. 思考プロセス（Reasoning / Thinking）とトークン集計の勘所

### 3.1 思考プロセスの保持と引き継ぎ

マルチステップのツール呼び出しを挟むエージェントでは、推論コンテキストの扱い方で使い勝手がはっきり分かれます。

* **OpenAI Chat Completions API**
  * 標準仕様に思考ブロックの概念がありません。OpenAI の推論モデルでは消費トークン数（`completion_tokens_details.reasoning_tokens`）のみが返り、次ターンへ推論状態を引き継ぐ仕組みを持ちません。
  * 一方で DeepSeek や vLLM などの互換サーバーでは `reasoning_content` のような独自拡張フィールドで思考テキストを返す実装が乱立しており、プロバイダーごとの方言吸収が欠かせません。
* **OpenAI Responses API**
  * デフォルトでは推論の要約（summary）のみ返却されます。
  * `previous_response_id` を使うステートフル運用ならサーバー側が推論状態を保持します。ステートレス運用（`store: false` 等）で推論を引き継ぐ場合は、リクエストに `include: ["reasoning.encrypted_content"]` を指定して暗号化データを受け取り、次ターンの `input` に無改変で戻します。
* **Anthropic Messages API**
  * 平文で読める `thinking` ブロックと改ざん検証用の `signature` が標準仕様として定義されています。
  * 次ターンでは `thinking` ブロックと `signature` をそのまま `assistant` メッセージに戻すことで推論を途切れさせずに継続でき、UI 側でも思考過程をリアルタイム表示しやすい利点があります。

### 3.2 トークン集計（Usage）のタイミングと計算式の罠

マルチプロバイダー環境でコスト計算バグを生みやすいのが、トークン数の通知タイミングと **内数／外数** の違いです。ここは本当に間違えやすいので、図で頭に入れておくのが安全です。

![OpenAIの内数カウントとAnthropicの外数カウントの違いを示す図](https://raw.githubusercontent.com/lumichy/Qiita/main/public/llm-api-protocols-chat-responses-messages-2026/token-usage-trap.jpg)

1. **通知タイミング**
   * **Chat Completions** — ストリーミング時はデフォルトで `usage` が返らず、`stream_options: {"include_usage": true}` を明示指定して最終チャンクで受け取る必要があります。途中キャンセル時はサーバー側の集計が得られません。
   * **Responses** — ストリーム末尾の `response.completed` イベントで一括返却されます（途中キャンセル時の集計は不可）。
   * **Anthropic Messages** — ストリーム冒頭の `message_start` イベントの時点で入力トークン数とキャッシュヒット数が通知されるため、途中キャンセルしても入力コストを正確に集計できます。
2. **キャッシュトークンの内数／外数**
   * **Chat Completions** — `usage.prompt_tokens` は **キャッシュ分を含む総入力数** （`prompt_tokens_details.cached_tokens` は内数）。通常入力 ＝ `prompt_tokens - cached_tokens`。
   * **Responses** （[Prompt Caching公式ガイド](https://developers.openai.com/api/docs/guides/prompt-caching)） — `usage.input_tokens` は **キャッシュ分を含む総入力数** （`input_tokens_details.cached_tokens` は内数）。通常入力 ＝ `input_tokens - cached_tokens`（書き込み課金対象モデルでは `cache_write_tokens` も差し引く）。
   * **Anthropic Messages** （[Messages API公式リファレンス](https://platform.claude.com/docs/en/api/messages)） — `usage.input_tokens` は **キャッシュ未命中分のみ** （外数）。総入力 ＝ `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`。

:::note info
**課金計算のワンポイント**
同じ「総入力トークン数」を出すだけでも、OpenAI 系は `input_tokens` をそのまま使い、Anthropic 系は3つのフィールドを足し算する必要があります。ここを共通関数に閉じ込めずに散らすと、キャッシュヒット率が上がった途端に請求額の見積もりが狂います。
:::

---

## 4. KV Cache（プロンプトキャッシュ）の制御設計

長いシステムプロンプトやツール定義を何度も送り直すエージェントでは、KV キャッシュの設計がコストと応答速度をダイレクトに左右します。

* **OpenAI Chat Completions API**
  * サーバー側でプロンプト先頭（プレフィックス）の一致を自動検出します。ただし完全ステートレスで毎回全履歴を組み立て直す前提のため、システムプロンプト内の現在時刻の更新やツール定義順の揺れといった些細な変化で先頭一致が崩れやすい点に注意が要ります。
* **OpenAI Responses API**
  * サーバー自動一致をベースにしつつ、**`prompt_cache_key`** による同一ワーカーへのルーティング最適化と、**`previous_response_id`** による差分送信を組み合わせられます。過去履歴をクライアント側で毎回再構築しない分、意図しないキャッシュ無効化を防ぎやすい設計です。
* **Anthropic Messages API**
  * **`cache_control: {"type": "ephemeral"}`** を任意のブロックに配置し、「先頭からここまでをキャッシュする」とハーネス側で明示制御できます（[Prompt Caching公式ドキュメント](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) ※トップレベル指定による自動キャッシュも選択可能）。
  * 実践的なハーネス設計では「最上位の `system` と `tools` は一切書き換えず、動的なシステム更新やツール追加は直前の `tool_result` 以降のメッセージに追記する」ことで、先頭プレフィックスのキャッシュヒット率を高く保ちます。

---

## 5. マルチモデル運用におけるクロスプロトコル変換の3ステップ

1 つの会話セッションの途中で異なるプロトコルのモデルへ切り替える場面（例：Anthropic ↔ OpenAI Responses ↔ Chat Completions）では、履歴をそのまま流し込むと署名エラーや ID 不整合で即座に失敗します。ハーネスのアダプタ層では次の **3ステップ** で変換するのが定石です。

![原本ログを保持したままコピーを変換して別プロトコルへ橋渡しする3ステップ](https://raw.githubusercontent.com/lumichy/Qiita/main/public/llm-api-protocols-chat-responses-messages-2026/cross-protocol-bridge.jpg)

1. **思考ブロックを通常テキストへ降格する**
   Anthropic の `signature`、Responses の `encrypted_content`、Chat Completions 互換各社の `reasoning_content` は、いずれも生成元プロトコル／モデル固有の仕様です。モデル切替時は署名・暗号文を破棄し、平文の思考内容があれば通常のテキストブロックへ降格して引き継ぎます。
2. **ツール呼び出し構造と ID を正規化・再マッピングする**
   * 構造変換 — `role: "tool"`（Chat Completions）↔ `function_call_output`（Responses）↔ `user.content[tool_result]`（Anthropic Messages）を相互変換し、Anthropic 向けでは `tool_result` を必ず `user` 配列の先頭へ寄せます。
   * ID 変換 — Responses は `call_id` と `fc_` 始まりのアイテム `id` を併用し、直前の `rs_` 推論アイテムとのペア整合性を厳格に検証します。Anthropic へ切り替える際は許可文字種に合う ID へマッピング表で一括置換し、逆に Responses へ切り替える際は旧 `fc_` ID を落として `call_id` のみを渡すことで検証エラーを防ぎます。
3. **ローカル原本ログと送信用ペイロードを分離する**
   変換処理は「そのリクエスト専用のディープコピー」に対してのみ適用し、ローカルの原本ログには元モデルの完全な署名・暗号化データを保持し続けます。こうしておけば、後続ターンで元のモデルへ戻した際も本来の推論コンテキストを失わずに済みます。

---

## 6. その他の主要プロトコル・人気度・各LLMプロバイダーの対応状況

### 6.1 3大プロトコル以外の主要規格

* **Google Gemini ネイティブ API** （`generateContent` / `Interactions API`）
  `contents` と `parts` の配列で動画・音声・PDF を含むネイティブなマルチモーダル入力を統一的に扱えます。ステートレスな `generateContent` に加え、サーバー側で会話状態を引き継げるステートフルな `Interactions API`（`previous_interaction_id`）も展開されています。
* **Amazon Bedrock Converse API**
  AWS 上で Claude、Amazon Nova、Llama、Mistral などを単一インターフェースで呼び出せる抽象化 API です。マルチモデル切替の手軽さが強みですが、Claude の最新機能（細かなキャッシュ制御や Extended Thinking 等）をフル活用したい場合は、Bedrock 上の [Anthropic Messages API エンドポイント](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-messages-api.html) を直接叩く構成が選ばれる傾向にあります。

### 6.2 人気度とエコシステム動向

現在の採用動向は、用途別に 3 つの層へはっきり分かれています。

1. **既存システム・推論互換の裾野では Chat Completions が依然最大**
   世界中のほぼすべての推論サーバー・SaaS・OSS ライブラリが対応しているため、「まず動かしたい」「どんなモデルにも繋ぎたい」ときの最大公約数として今なお最大の稼働数を誇ります。
2. **コーディングエージェント・ハーネス界隈では Anthropic Messages が急拡大**
   Claude Code を中心とするエージェントエコシステムの広がりに伴い、DeepSeek、OpenRouter、vLLM、Ollama、Amazon Bedrock、Google Cloud Vertex AI などがこぞって `/v1/messages` 互換エンドポイントを整備しました。Anthropic 以外のモデルを Anthropic SDK や Claude Code から直接動かす流れが定着しています。
3. **ステートフルな長時間エージェント・エンタープライズ基盤では OpenAI Responses が伸長**
   OpenAI の新規開発推奨 API であることに加え、Azure AI Foundry、xAI（Grok）、Amazon Bedrock、OpenRouter、vLLM などが `/v1/responses` に対応し、サーバー主導のステート管理を活かした次世代エージェント基盤として普及が進んでいます。

### 6.3 主要LLMプロバイダー・クラウド・ランタイムの対応マトリクス

| プロバイダー / 基盤 | Chat Completions (`/v1/chat/completions`) | OpenAI Responses (`/v1/responses`) | Anthropic Messages (`/v1/messages`) | 備考・独自API |
| :--- | :---: | :---: | :---: | :--- |
| **OpenAI** | ○ レガシー維持 | ◎ ネイティブ推奨 | × | 新機能は Responses が主軸 |
| **Anthropic** | × | × | ◎ ネイティブ | Messages API が唯一の標準 |
| **Google (Gemini / Vertex AI)** | ○ 互換あり | ×（ゲートウェイ経由） | ○（Vertex AI 上の Claude） | ネイティブは `generateContent` / `Interactions API` |
| **DeepSeek** | ◎ 公式メイン | × | ○ 公式互換（[`/anthropic`](https://api-docs.deepseek.com/guides/anthropic_api/)） | Claude Code 連携向けに Anthropic 互換を提供 |
| **xAI (Grok)** | ○ レガシー維持 | ◎ 公式メイン | △ 非推奨（レガシー扱い） | Responses API と gRPC へ移行 |
| **Azure AI Foundry** | ○ 公式対応 | ◎ 公式対応（[Azure REST](https://learn.microsoft.com/ja-jp/rest/api/microsoft-foundry/azureopenai/responses)） | ○（Foundry 上の Claude） | エンタープライズ認証・閉域接続対応 |
| **Amazon Bedrock** | ○ 互換提供 | ○ 互換提供 | ◎ 公式対応（`runtime` / `mantle`） | 統一APIとして `Converse API` を提供 |
| **OpenRouter** | ◎ メイン | ○ 対応（[ステートレスのみ](https://openrouter.ai/docs/api_reference/responses/overview)） | ○ 対応（[`/v1/messages`](https://openrouter.ai/docs/api/api-reference/anthropic-messages/create-a-message)） | Responses の `previous_response_id` は非対応 |
| **vLLM** （OSS推論サーバー） | ◎ メイン | ○ 対応（[公式ドキュメント](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/)） | ○ 対応（[`vllm.entrypoints.anthropic`](https://docs.vllm.ai/en/stable/api/vllm/entrypoints/anthropic/)） | 自社GPU環境で3プロトコルすべてを提供可能 |
| **Ollama** （ローカルLLM） | ◎ メイン | × | ○ 対応（`/v1/messages`） | ローカルモデルから Claude Code 等へ接続可能 |

---

## 7. 強み・弱みと選定ガイド

### OpenAI Chat Completions API

* **強み** — 圧倒的な互換性とエコシステムの広さ。OpenAI SDK の `base_url` を差し替えるだけで数十のプロバイダー・ローカル LLM へ接続できる。
* **弱み** — 推論コンテキストの標準仕様がなく、ツール呼び出しやマルチモーダル返却に構造的な制約が残る。

### OpenAI Responses API

* **強み** — `previous_response_id` によるサーバー側履歴管理で実装が非常にシンプル。`prompt_cache_key` と自動プレフィックス一致で手軽にキャッシュ恩恵を得られる。
* **弱み** — 推論の生テキストが見えず、ステートレス運用時は暗号化データの明示受け渡しが必要。途中キャンセル時のトークン集計も難しい。

### Anthropic Messages API

* **強み** — 平文 `thinking` による思考過程の可視化、`cache_control` による精密なキャッシュ境界制御、`message_start` による途中キャンセル時の正確な原価計算が可能。互換対応プロバイダーも急増中。
* **弱み** — `user` / `assistant` 交互ルールや `tool_result` 先頭配置、`signature` 保持などクライアント側の実装制約が多い。

### 結局どれを選ぶべきか？

* **最小コストで幅広いモデル・ローカル LLM へ繋ぎたい、単純なチャットやワンショット処理が中心** → **Chat Completions API**
* **長い会話やツール往復の履歴管理・キャッシュ最適化をサーバーに任せて素早く作りたい** → **OpenAI Responses API**
* **キャッシュ境界のチューニング、思考プロセスの UI 表示、厳密な課金計測までハーネス側で握りたい** → **Anthropic Messages API**

---

## まとめ

LLM API プロトコルは今、「広く繋がる **Chat Completions** 」「サーバー主導で長期セッションを捌く **OpenAI Responses** 」「ハーネス主導でキャッシュと思考を精密制御する **Anthropic Messages** 」という 3 極構造で使い分けられるフェーズに入っています。

新規開発では、目先のモデル性能だけでなく、ツール往復の頻度・キャッシュ戦略・将来的なマルチモデル切替の有無まで見据えてプロトコルを選んでおくと、後からの手戻りがぐっと減ります。皆さんのプロジェクトでは現在どのプロトコルを基準にしていますか？マルチプロバイダー対応でハマったポイントがあれば、ぜひコメントで共有してください。
