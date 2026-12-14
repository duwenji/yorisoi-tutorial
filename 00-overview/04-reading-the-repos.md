# 0-4 リポジトリの歩き方

[目次](../README.md) ＞ 第 0 部 ＞ 0-4

## この章で学ぶこと

- 主な 3 つのリポジトリ（platform・sanpoguide・console）のフォルダ構成と、どこに何があるか
- 文書（方針・契約書・設計書）の役割と読む順番
- コードの中で迷ったときの手がかり

## SanpoGuide のフォルダ

SanpoGuide のコードは 2 つのリポジトリに分かれています。ほかの付き添いアプリとも共有する部品は `yorisoi-platform` にあり、散歩の動きそのもの（常駐サービス・話す判断・画面・設定・記録）も、同じく歩くアプリの TabiGuide と共有する部品 `kit-walk` として yorisoi-platform にあります。`yorisoi-sanpoguide` に残るのは、アプリの入口と、アプリごとの値と、プロンプト・パックです。アプリは、yorisoi-platform が GitHub Packages に公開した版を使います。

```
yorisoi-sanpoguide/
├── app/                         Android アプリ本体（モジュール :app）
│   └── src/
│       ├── main/java/io/github/duwenji/yorisoi/sanpoguide/
│       │   ├── SanpoApp.kt      kit-walk の WalkApplication を受け継ぎ、アプリごとの値（WalkProfile）を渡す
│       │   ├── ui/              MainActivity（kit-walk の WalkActivity を受け継ぐだけ）
│       │   ├── station/         アプリのプロファイル（SanpoProfile）、組み込みのチャンネルの一覧
│       │   └── report/          チャンネルや発言の通報の宛先
│       └── test/                単体テスト（アプリの値・プロンプトの比べ）
├── prompts/                     プロンプト・パック（:prompts、素の JVM）
│   └── src/main/
│       ├── kotlin/…/prompt/              プロンプト・パック（Prompts）、組み込みのチャンネル、審査の見本
│       └── resources/sanpoguide/         組み込みのチャンネルとプロンプトの文面
├── store/                       Google Play に載せる絵・スクリーンショット・動画（第 10 部）
├── tools/                       Google Play の操作（play.mjs）、散歩の記録の集計
├── docs/                        アプリの文書
├── gradle/libs.versions.toml    依存ライブラリの版の一覧（yorisoi-platform の版もここ）
├── build.gradle.kts             ビルドの設定（全体）
└── settings.gradle.kts          どのモジュールがあるか、部品をどこから取るか

yorisoi-platform/                エコシステム共通の方針・契約と、アプリをまたいで使う部品
├── core-format/                 コア: チャンネル・パッケージと素材集の形式、署名の確認、リストの文書（素の JVM）
├── core-prompt/                 コア: プロンプトのテンプレートの仕組み（素の JVM）
├── core-text/                   コア: 文章の機械の確認と、読み上げる前に除く書き方（素の JVM）
├── core-web/                    コア: 話の準備で読むウェブの決まり（台帳・robots.txt・ページの本文）（素の JVM）
├── core-agent/                  コア: 準備役の決まり（道具の定義・往復と回数・筋の確かめ）（素の JVM）
├── core-walk-prompts/           コア: 歩くアプリのプロンプト・パックの形（ファイルの名前・読み方・スロットの差し込み方）（素の JVM）
├── kit-ui/                      キット: よりそいの緑・画面の上部のバー・アイコンの背景
├── kit-voice/                   キット: 読み上げ、背景音
├── kit-llm/                     キット: AI の接続（自分のキー・運営の AI の中継）、API キーの暗号化、回数、返事の確認
├── kit-billing/                 キット: アプリ内の購入（たっぷりプラン）
├── kit-geo/                     キット: スポット・施設・ルート・写真・天気の取得、地図、スポットのタイル、よく通る道、市区町村
├── kit-mood/                    キット: 雰囲気
├── kit-companion/               キット: 話す判断のルールとゲート、乗り物の見分け、散歩の詳しい記録（素の JVM）
├── kit-channel/                 キット: アプリの中のチャンネル、第三者のチャンネルの取り込み（remote/）、素材ときっかけ（material/）（素の JVM）
├── kit-local-materials/         キット: その場の素材（スタジオ・一言）
├── kit-songs/                   キット: 運営が配る季節の歌
├── kit-calendar/                キット: その日の暦の事実（素の JVM）
├── kit-web/                     キット: 端末からページを読む作法とキャッシュ（素の JVM）
├── kit-agent/                   キット: 準備役をアプリで動かす（いつ・上限・筋のキャッシュ）（素の JVM）
├── kit-agent-tools/             キット: 準備役の標準の道具（素の JVM）
├── kit-app/                     キット: 3 つのアプリに共通の部品のつなぎ方（準備役の AgentHub・Research）
├── kit-walk/                    キット: 歩くアプリ（SanpoGuide・TabiGuide）の散歩そのもの（下で見ます）
├── site/                        GitHub Pages で公開するページ（アプリのプライバシーポリシーなど）
├── tools/                       開発の道具（記録したプロンプトを AI に送り直す prompt_replay.py）
└── docs/                        共通文書（overview/・contracts/・policies/・requirements/・operations/）とアプリの手引き
```

散策ガイドのアプリのコードを読むときは、たいてい `kit-walk` を開きます（[kit-walk/README.md](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/README.md)）。

```
yorisoi-platform/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/
├── app/          部品の組み立て（WalkApplication）と、アプリごとの違い（WalkProfile）
├── service/      常駐サービス WalkService、きっかけの見せ方（CueShow）
├── ui/           画面（WalkActivity の中のメイン・計画・設定・記録・チャンネル）と ViewModel
├── companion/    話しかけの判断（TalkDecider・天気の急変・施設・スポットの選び方・周りの見どころ）
├── guide/        AI への解説の頼み方とキャッシュ、参考の文章
├── material/     アプリの素材提供者（AI・定型文・写真・背景音・絵）と、見せ方
├── history/      散歩の記録
├── settings/     設定
├── diagnostics/  開発者モードの詳しい記録の書き出し
└── station/      チャンネルの値をプロンプト・パックに入れる、AI の回数の目安
```

パッケージ（フォルダ）は **機能ごと** に分かれています。「画面・ロジック・データ」のような層ごとではありません。たとえば話しかけに関わるものは `companion/` に集まっています。何かを探すときは、まず機能の名前でフォルダを探してください。

全体の図は [yorisoi-sanpoguide/docs/design/architecture.md](https://github.com/duwenji/yorisoi-sanpoguide/blob/main/docs/design/architecture.md) にあります。アプリとキットの 3 層（3 つのアプリに共通のキット → 歩くアプリの kit-walk → 各アプリ）は [5-5](../05-station-format/05-second-app.md) で読みます。

## yorisoi-console のフォルダ

```
yorisoi-console/
├── packages/
│   ├── protocol/        platform API-CHANNEL-LIST の文書の作成と検証（署名・要約・鍵セット）★第 6 部
│   └── api-types/       管理 API の型（OpenAPI から生成）
├── api/src/
│   ├── publish/         公開の処理（リストを作って署名して置く）★第 6 部
│   ├── console/         管理 API
│   ├── notify/          チャンネル提供者・素材提供者へのメール
│   ├── mail/            運営あてのメールの転送
│   ├── local/           その場の素材（スタジオ・一言）の API
│   └── relay/           運営の AI の中継（アプリからの AI の呼び出しを、運営の鍵で取り次ぐ）
├── web/                 画面（React）
├── validator/           機械審査（Kotlin）
├── infra/               AWS CDK
├── conformance/         platform API-CHANNEL-LIST の準拠テスト ★第 6 部
├── tiles/               スポットのタイルを作る（Python、8-10）
├── songs/               季節の歌を作って配る（Python）
├── tools/
│   ├── root-key/        ルート鍵の CLI ★第 6 部
│   ├── provision/       初期登録
│   └── e2e/             通しの確認
└── docs/                文書
```

こちらは **パッケージ（npm workspace）ごと** に分かれています。`packages/protocol` はほかの多くのパッケージから使われる共通部品です。

全体の図は [yorisoi-console/docs/design/architecture.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/design/architecture.md) にあります。

## 文書の読み方

3 つのリポジトリには、コードと同じくらい大事な文書があります。共通ルールと各システムの実装判断は、正本となるリポジトリの文書で確認します。

| 種類 | 何が書いてあるか | 読むとき |
|---|---|---|
| README.md | 何のためのリポジトリか、使い方 | 最初に |
| architecture.md | 部品の構成を図で | 全体をつかみたいとき |
| 方針・決まり（platform `docs/overview/`、console `docs/design/architecture.md` の「決まり」） | 決めたことを 1 行ずつ ID 付きで。比べた案は、検討中の ADR（`docs/decisions/`）と git の履歴に残る | 「なぜこうなっているのか」と思ったとき |
| API 契約書 | システムの間でやりとりするデータの形と約束 | 境界のコードを読むとき |
| データモデル（DM） | 何をどう保存するか | データベースのコードを読むとき |
| 設計書（DES） | 実装の細部 | 特定の機能を深く読むとき |
| TODO.md | 進め方、次にやること | 今どこまでできているか知りたいとき |
| 利用ガイド（SanpoGuide と console の `docs/`） | 立場ごとの使い方 | 実際に操作するとき |

### 文書番号を手がかりにする

コードのコメントには、よく文書の番号が出てきます。

```ts
/** Builds the channel list and signs its digest (API-CHANNEL-LIST P-8). */
```

これは「この関数は platform の API-CHANNEL-LIST、決定事項 P-8 に従っている」という意味です。**コードだけでは分からない「なぜ」は、この番号から正本をたどります。** 第 6 部では、このつながりを何度もたどります。

主な文書の場所:

| 番号 | 文書 | 場所 |
|---|---|---|
| platform API-SECRET-MESSAGES | 秘密メッセージ サーバー API 契約書（OpenAPI は `docs/api/`） | [API-SECRET-MESSAGES](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-SECRET-MESSAGES.md) |
| platform API-CHANNEL-LIST | 承認済みチャンネル・リスト契約 | [API-CHANNEL-LIST](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-CHANNEL-LIST.md) |
| platform API-CHANNEL-PACKAGE | チャンネル・パッケージ形式 | [API-CHANNEL-PACKAGE](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-CHANNEL-PACKAGE.md) |
| platform API-MATERIALS | 素材提供者インタフェース（素材集の形式を含む） | [API-MATERIALS](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-MATERIALS.md) |
| platform CHANNELS | チャンネルの決まり。第三者のチャンネルは審査と署名を経たものだけ取り込む | [CHANNELS](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/channels.md) |
| platform MATERIALS | 素材の決まり。種類・作る人と責任・出し方の順番 | [MATERIALS](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/materials.md) |
| platform ECOSYSTEM | エコシステムの共通基盤の決まり | [ECOSYSTEM](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/yorisoi-ecosystem.md) |
| platform 関係者と共通用語 | 散策者・チャンネル提供者・素材提供者・運営、リスト | [関係者と共通用語](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/roles-and-vocabulary.md) |
| platform の審査方針 | チャンネルの確認・承認・取り下げ | [チャンネル審査方針](https://github.com/duwenji/yorisoi-platform/blob/main/docs/policies/channel-review.md) |
| console ARCH-001 | AWS の構成と、その決まり | [console ARCH-001](https://github.com/duwenji/yorisoi-console/blob/main/docs/design/architecture.md) |
| console API-001 | 管理 API | [yorisoi-console/docs/contracts/console-api.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/contracts/console-api.md) |
| console DM-001 | データモデル | [console DM-001](https://github.com/duwenji/yorisoi-console/blob/main/docs/design/data-model.md) |
| console 文書一覧 | console の設計・ガイド・運用文書 | [console docs/README.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/README.md) |

**番号はリポジトリごとに付けている** ので注意してください。たとえば console の `API-001` は管理 API で、platform の契約は `API-SECRET-MESSAGES` のように主題の名前で呼びます。platform 文書は canonical ID、console 文書は `console` を添えて呼びます。一覧は [platform ADR 一覧](https://github.com/duwenji/yorisoi-platform/blob/main/docs/README.md)、[platform API 契約一覧](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/README.md)、[console 文書一覧](https://github.com/duwenji/yorisoi-console/blob/main/docs/README.md)を参照してください。

## コードの中で迷ったら

1. **入口から追う**: アプリなら kit-walk の `WalkApplication`・`WalkActivity`・`WalkService`、管理システムなら各 Lambda の `handler.ts`
2. **テストを読む**: テストは「この関数に何を渡すと何が返るか」の具体例の集まりです。本体より先に読むと分かりやすいことがよくあります
3. **コメントの文書番号を引く**: 「なぜ」が分かります
4. **全文検索する**: VS Code の検索（Ctrl+Shift+F）で、関数名や、エラーメッセージの文字列を探す

## 確認問題

<details>
<summary>問 1. コードのコメントに「(API-CHANNEL-LIST P-6)」とあったら、何を見ればよいですか。</summary>

[platform API-CHANNEL-LIST](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-CHANNEL-LIST.md) の決定事項 P-6 です。そのコードがなぜそうなっているかの理由が書いてあります。

</details>

<details>
<summary>問 2. SanpoGuide で「天気の急変を知らせる」コードを探すなら、まずどのフォルダを見ますか。</summary>

yorisoi-platform の `kit-walk` の `companion/` です（話しかけの判断が集まっている）。実際に `WeatherChange.kt` があります。天気そのものを取るのは、地図や場所の情報と同じ `kit-geo` の `weather/`（`WeatherClient.kt`）で、急変を見つける `WeatherChangeDetector` もそこにあります。

</details>

---

前: [0-3 開発環境の準備](03-setup.md) ／ 次: [1-1 Kotlin の文法](../01-kotlin-android/01-kotlin-syntax.md)。先に [第 6 部 信頼の仕組み](../06-trust/01-why-signatures.md) へ進むこともできます
