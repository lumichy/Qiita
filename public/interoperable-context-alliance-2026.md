---
title: NVIDIA・Microsoft・OpenAI・Notionが連合発足！「持ち運べるコンテキスト」とAnthropic不参加の裏側
tags:
  - AI
  - Agent
  - MCP
  - OpenAI
  - NVIDIA
private: false
updated_at: '2026-12-10T22:43:08+09:00'
id: 4561d9f14d73576b3149
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

![NVIDIA・Microsoft・OpenAI・Notionが約束した「持ち運べるコンテキスト」とAnthropic空席のカバー図](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/cover.jpg)

3か月かけて AI エージェントに自社の業務ルールやレビュー手順を教え込んだのに、別のエージェントへ乗り換えた瞬間、またゼロから教え直しになる——2026年後半、個人・企業ともに AI エージェントの導入が本格化するなかで、この「デジタルの記憶喪失」とベンダーロックインが深刻な壁になり始めています。

こうした状況を受け、現地時間 **2026年12月7日** 、**NVIDIA・Microsoft・OpenAI・Notion** の 4 社が連名で公開書簡「[Interoperable Context（相互運用可能なコンテキスト）](https://interoperable-context.org)」を発表しました。業界連合とワーキンググループを立ち上げ、異なる AI エージェント間で業務コンテキストを持ち運べるようにする構想です。

ところが、この発表には一つ大きな違和感があります。公開書簡が中核標準の筆頭に挙げた **MCP** （Model Context Protocol）は **Anthropic** が生み出した規格であるにもかかわらず、**発起人 4 社の中に Anthropic の名前が入っていない** のです。

![NVIDIA・Microsoft・OpenAI・Notionの円卓の中央にAnthropic発のMCPが置かれた構図](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/anthropic-absence-mcp.jpg)

この記事では、4 社連合が約束した「持ち運べるもの／残してよいもの」の線引き、すでに存在する MCP や Agent Skills との本質的な違い、なぜこのタイミングで動いたのかという 3 つの動機、そして現場の開発者・企業が今から備えるべき現実的な一手までを整理します。

:::note info
**動画解説もあわせてどうぞ**
この記事の内容を図解アニメーションでテンポよくまとめた動画解説も公開しています。まず全体像を映像でサクッと掴みたい方は、こちらもあわせて参考にしてください。
* YouTube：[エージェントのスーツケース解説動画](https://youtu.be/hRd9tkTYfME?si=LCD9_rHiZB_8phpZ)
* TikTok：[エージェントのスーツケース解説動画（@lumichy1）](https://www.tiktok.com/@lumichy1/video/7717655532173053191?is_from_webapp=1&sender_device=pc)
:::

---

## 1. クイックリファレンス：「Interoperable Context」連合の概要

まずは今回の発表の骨子を一覧で押さえておきます。

| 項目 | 内容 |
|---|---|
| **発表日** | 2026年12月7日（現地時間） |
| **発起人** （4社） | NVIDIA（計算基盤）、Microsoft（OS・業務ソフト）、OpenAI（基盤モデル）、Notion（コラボレーションアプリ） |
| **不参加の主要プレイヤー** | Anthropic（MCP・Agent Skills の生みの親だが発起人リストに不在） |
| **中核に据えた既存4仕様** | MCP、`AGENTS.md`、Agent Skills、Agent Plugins |
| **持ち運べる対象** | 企業ナレッジベース、作業指示（`AGENTS.md`）、スキル、プラグイン、エージェントが生成した成果物 |
| **残してよい非公開対象** | ユーザーの会話履歴、長期記憶、個人の好み、ベンダー独自のモデルパラメータ |
| **進捗・期限** | ワーキンググループの外部メンバー募集を開始した段階。**書簡内に具体的な期限は未記載** |
| **公式サイト** | [https://interoperable-context.org](https://interoperable-context.org) |

---

## 2. 何を持ち運べて、何を残してよいのか？4つの仕様と「赤い境界線」

連合が掲げる最大のゴールは、ユーザーが積み上げたエージェント資産の **ポータビリティ** （持ち運びやすさ）です。公開書簡では、すでにある次の **4つの技術仕様** を出発点として明記しました。

![赤いスーツケースに収まるMCP・AGENTS.md・Skills・Pluginsの4つの標準仕様](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/alliance-4-standards.jpg)

1. **[MCP](https://modelcontextprotocol.io)** （Model Context Protocol） — 外部データベースや API ツールと繋がる共通の接続口
2. **[AGENTS.md](https://agents.md)** — リポジトリやプロジェクトの作業ルールを記すエージェント向け README
3. **[Agent Skills](https://agentskills.io)** — 業務手順・テンプレート・スクリプトを再利用できるフォルダ構成パッケージ
4. **Agent Plugins** — エージェントの拡張機能を配布・組み込みする仕組み

4 社はこれら既存標準への対応を広げつつ、プロトコルの空白領域については新しい仕様を共同策定するとしています。目指すのは、**あるエージェントが作った文書や途中成果物を、別のベンダーのエージェントがそのまま引き継いで仕事を進められる状態** です。

### 「全部つなぐ」わけではない：データ主権のレッドライン

ここで見落とせないのが、公開書簡が意図的に引いた **公開と非公開の境界線** です。

![持ち運べる業務資産とプラットフォーム内に残してよい非公開状態の境界線](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/public-vs-private-boundary.jpg)

* **持ち運べることを求めるもの** （Portable Context）
  * 企業のナレッジベース、プロジェクトの作業指示（`AGENTS.md`）、スキル（Skills）、プラグイン、エージェントが作成した文書などの成果物
* **プラットフォームに残してよい非公開のもの** （Private State）
  * ユーザーの会話履歴（Conversation histories）、長期記憶（Memories）、個人の好みの設定、ベンダー独自のモデルパラメータ

※ 報道の一部では「記憶とスキルのシームレスな移行」といった表現も見られますが、公開書簡の原文では **会話履歴や長期記憶は元のプラットフォーム内部にとどめて構わない** と明確に線引きされています。これは、「相互運用」という大義名分が、大手同士でユーザーの私的な会話ログを吸い上げ合う口実になるのを防ぐための防波堤です。

---

## 3. 既存の MCP や Agent Skills とは何が違うのか？

「すでに MCP も Agent Skills もオープン標準として公開されているのに、なぜわざわざ新しい連合が必要なのか？」——ここを整理すると、今回のニュースの解像度が一気に上がります。

一言でいえば、MCP や Agent Skills は **部品の設計図** であり、今回の連合は **家全体の配電の取り決め** にあたります。違いは次の 3 点に分解できます。

| 観点 | MCP / Agent Skills（既存仕様） | Interoperable Context 連合 |
|---|---|---|
| **解決する課題** | MCP ＝ 接続（USB-C の口）、Skills ＝ 手順パッケージ（SOP） | プラットフォーム間で互いに認め合い、資産を移行できること（Portability） |
| **主導する顔ぶれ** | もともと Anthropic が発表し、一部を中立財団（[AAIF](https://aaif.io)）へ寄贈 | **作る側** （OpenAI・NVIDIA）と **動かすホスト側** （Microsoft・Notion）の双方向連名 |
| **扱う範囲** | ファイル形式やインターフェース仕様のみ | 技術仕様の上にある、データ主権とプライバシーのビジネス合意 |

![4つのプラットフォームを跨いで相互承認・資産移行・プライバシー境界を定める連合の役割](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/platform-portability-layer.jpg)

ファイル形式がいくらオープンになっていても、プラットフォーム大手が「他社のエージェントが作った成果物やスキルを自社アプリで読み込む気があるか」は別問題です。今回初めて、**エージェントを作る側とエージェントが常駐して働くホストアプリ側が同じ書簡で双方向の互換性を約束した** 点に大きな意味があります。

---

## 4. なぜ今なのか？4社が動いた 3 つの動機

Bloomberg 報道（36Kr 記事経由）によると、今回の協力で最初に声を上げたのは **Notion** でした。4 社が 2026 年末というタイミングで手を組んだ背景には、3 つの切実な動機があります。

### 動機①：Notion 上で「エージェントが生むデータ量」が人間を超えた

Notion の共同創業者兼 CEO である Ivan Zhao は、**2026年11月に Notion 上で AI エージェントが生成したデータ量が、人間のユーザーが生んだデータ量を上回った** と明かしました。

![2026年11月にNotion上でエージェントが生んだデータ量が人間を上回ったことを示す天秤](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/notion-agent-data-surpass.jpg)

チャットボットの時代なら、返ってきた答えをコピーして別のツールへ貼れば終わりでした。しかしエージェントが業務をこなすと、手を入れた文書、調整した手順、次の工程で使う途中成果物が大量に溜まっていきます。

Microsoft でエージェント・Copilot 事業を率いる Charles Lamanna も「顧客自身が、エージェントが職場で生み出しているデータの膨大さに必ずしも気づいていない」と指摘しています。もしこれらが 1 社のエージェント製品に閉じ込められたままだと、乗り換えコストが高すぎて企業は大規模導入に踏み切れません。NVIDIA の Kari Briski が言及した「システムをまたいで信頼を判断する共通のモデルリスク枠組み」も、まさにこの延長線上にあります。

### 動機②：大手サイトによる「サードパーティエージェント締め出し」への対抗

2026年秋以降、Amazon、eBay、ユナイテッド航空といった大手サービスが `robots.txt` や販売チャネル方針を変更し、サードパーティの AI エージェントによるアクセスを相次いで遮断する動きが広がりました。

![Amazon・eBay・ユナイテッド航空がrobots.txt等で外部エージェントを締め出した壁のイメージ](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/robots-txt-wall.jpg)

外部プラットフォームの「データの壁」が高くなる一方の状況で、計算基盤（NVIDIA）、基盤モデル（OpenAI）、業務の入り口（Microsoft・Notion）が組んで標準的なコンテキスト交換ルールを広げることは、SaaS エコシステム全体を開かせる圧力としても機能します。

### 動機③：プロトコルの主導権争いと Anthropic の不在

3 つ目が、もっとも政治的な駆け引きです。現在、Anthropic の Claude Code や Claude Cowork は先行者の強みで多くの開発者・業務ユーザーを掴んでおり、エコシステムの基盤である MCP も Anthropic 発の規格です。

OpenAI・Microsoft・NVIDIA が、その MCP を複数社で共同運営する連合の枠組みへ取り込み、`AGENTS.md` や Agent Skills・Plugins までまとめて上位レイヤーで束ねることで、**特定 1 社によるプロトコルの独占的な解釈権を薄め、自分たちに有利なオープン標準陣営を形成する** 狙いが透けて見えます。

---

## 5. 開発現場と企業にとって何が変わるのか？今からできる備え

この構想が本当に回り始めると、エージェント産業の競争ルールは大きく変わります。

![開発・運用・カスタマーサポートの複数エージェントが権限付きで同じナレッジベースを参照する図](https://raw.githubusercontent.com/lumichy/Qiita/main/public/interoperable-context-alliance-2026/enterprise-multi-agent.jpg)

* **企業・チームにとって** — 開発はコーディング特化エージェント、運用は議事録・障害対応エージェント、カスタマーサポートは別ツール……というマルチエージェント運用で、それぞれの権限の範囲で同じナレッジベースを参照し、前任エージェントの成果物をそのまま引き継げるようになります。
* **AI スタートアップにとって** — 「移行しにくさ（ロックイン）」で顧客を縛り付ける戦略が効きにくくなります。代わりに、既存リポジトリの `AGENTS.md` を読み込んでテストをより安定して通せるか、納品品質と権限管理がどれだけ堅牢か、という **実行の質そのもの** で勝負する市場へ移っていきます。
* **開発者の仕事の重心** — モデルごとに似たような接着コード（グルーコード）を書き直す作業から、プラットフォームをまたいで使い回せる **業務スキルの整備** と、**企業向け権限監査ゲートウェイの設計** へと軸足が移っていきます。

### 冷静に見ておくべき制約と、今日から取れる一手

とはいえ、過度な期待は禁物です。公開書簡には **いつまでに何を実現するかという具体的な期限が一切書かれていません**。ワーキンググループも外部メンバーの募集を始めたばかりの段階です。さらに、MCP の生みの親である Anthropic がこの枠組みにどう応じるかによって、2027 年の標準化の行方は大きく変わります。

それでも、現場の私たちが今日から始められる一番堅実な対策ははっきりしています。

* プロジェクト固有のルールや制約は **`AGENTS.md`** にプレーンテキストで残す
* 再現させたい業務手順やチェックリストは **`Agent Skills`** 形式で切り出しておく
* 外部ツール連携は極力 **`MCP`** 越しに疎結合にしておく

特定のチャット UI の中だけにノウハウを閉じ込めず、標準ファイルとしてリポジトリや共有ナレッジに外出ししておくだけで、2027 年にどの陣営が主導権を握っても、そのままスーツケースに詰めて持ち運べる状態を作れます。

皆さんのチームではすでに `AGENTS.md` や `Skills` でコンテキスト資産を外出ししていますか？また、Anthropic がこの連合に合流するかどうか、どう予想されますか？ぜひコメントで教えてください。

---

### 参考資料・一次情報

* [Interoperable Context 公開書簡（公式サイト）](https://interoperable-context.org)
* [Model Context Protocol（MCP）公式サイト](https://modelcontextprotocol.io)
* [Agent Skills 公式サイト](https://agentskills.io)
* [AGENTS.md 公式サイト](https://agents.md)
* [Agentic AI Foundation（AAIF）公式サイト](https://aaif.io)
* [元報道（36Kr / AI前線・冬梅、2026年12月8日）](https://36kr.com/p/4103023817197314)
