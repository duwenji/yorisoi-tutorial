# 11-3 GitHub Actions を読み比べる

[目次](../README.md) ＞ 第 11 部 ＞ 11-3

> GitHub Actions の仕組みと最小の使い方は [技術カード: GitHub Actions](../ref/github-actions.md) にあります。公開のワークフローは [5-3](../05-station-format/03-publish.md)、管理システムの CI の 1 行ずつの読み方は [9-4](../09-console/04-ci.md) で見ました。

## この章で学ぶこと

- 2 つのリポジトリにある 4 つのワークフローの全体像と、非公開のアプリの 3 つを手元で確かめる仕組み（local-ci）
- きっかけ（`pull_request`・`push`・タグ）ごとに、何が試されるのか。`pull_request` は「マージしたあとの姿」で試す
- platform・アプリ・console の確かめ方を並べて、同じところと違うところを読む
- `concurrency`、失敗したときだけ報告を残す、キャッシュ、アクションの版
- 練習用のリポジトリで CI を落とし、ログと成果物を読む

## 4 つのワークフロー

ワークフローがあるのは、公開のリポジトリの yorisoi-platform と yorisoi-console だけです。非公開のアプリの 3 つ（yorisoi-sanpoguide・yorisoi-cycleguide・yorisoi-tabiguide）は、Actions を使わず手元で確かめます（下の「アプリの 3 つは手元で確かめる」）。yorisoi-channels とこのチュートリアルにはありません。

| リポジトリ | ワークフロー | きっかけ | すること |
|---|---|---|---|
| yorisoi-platform | [ci.yml](https://github.com/duwenji/yorisoi-platform/blob/main/.github/workflows/ci.yml) | PR、`main` への push | 全モジュールのテスト・lint・公開の形にできるか |
| | [publish.yml](https://github.com/duwenji/yorisoi-platform/blob/main/.github/workflows/publish.yml) | タグ `v*` | タグと版の照合 → テスト → 全モジュールを公開 |
| | [pages.yml](https://github.com/duwenji/yorisoi-platform/blob/main/.github/workflows/pages.yml) | `site/` を変えた `main` への push、手で動かす | `site/` を GitHub Pages に出す（[11-6](06-pages-releases.md)） |
| yorisoi-console | [ci.yml](https://github.com/duwenji/yorisoi-console/blob/main/.github/workflows/ci.yml) | PR、`main` への push | 型・テスト・platform のスキーマの写しの照合・画面のビルド・機械審査・CDK の合成・タイルと歌のバッチのテスト |

### アプリの 3 つは手元で確かめる

非公開のリポジトリの Actions は、有料の枠を使います。アプリの 3 つは、支払いの上限で Actions が始まらなくなったので、ワークフローを外し、同じことを開発者のパソコンで流す道具を platform の [tools/local-ci](https://github.com/duwenji/yorisoi-platform/tree/main/tools/local-ci) に置いています。

| 道具 | すること |
|---|---|
| `check.sh <アプリ> <PR の番号か main>` | PR の先頭のコミットを一時の worktree に出し、`./gradlew test lint assembleRelease` を流す。結果を、そのコミットの印（commit status、名前は `local-ci`）として GitHub に付ける |
| `publish-prompts.sh <アプリ>` | `main` の最新で作業ツリーが空なことを確かめ、タグ `prompts-v<版>` を打って push し、プロンプト・パックを公開して、公開されたことを確かめる |

```sh
cd ../yorisoi-platform
bash tools/local-ci/check.sh cycleguide 200
```

```text
yorisoi-cycleguide 404e53e（200）を流します。ログ: C:\Users\...\Temp/local-ci-cycleguide-404e53e.log
通りました（local-ci: success）
```

PR の画面には、Actions の CI と同じ場所に `local-ci` の印が出ます。印は GitHub の [commit status の API](https://docs.github.com/ja/rest/commits/statuses) で付けます。Actions がなくても、「このコミットは確かめた」という記録を PR に残せます。

- **一時の worktree で流す**: 自分の作業ツリーを汚さず、PR のコミットそのものを試します。Actions の `pull_request` と違い、「main にマージした姿」ではなく PR の先頭を試します
- **署名の鍵は渡さない**: Actions と同じく、鍵のない状態で `assembleRelease` が通るかを見ます。渡すのは Android SDK の場所（`sdk.dir`）だけです
- **daemon を残さない**: Gradle の daemon は、ビルドのあとも一時の worktree のファイルをつかんだまま残ります。道具専用の置き場（`-Dorg.gradle.daemon.registry.base`）で起動し、終わったらその置き場の daemon だけを `--stop` で止めます

```sh
gh run list -R duwenji/yorisoi-platform --branch main --limit 4
```

```text
completed	success	Merge pull request #276 from duwenji/docs/release-runbook	CI	main	push	49303507446	3m38s	2026-12-14T14:00:29Z
completed	success	Merge pull request #275 from duwenji/fix/gitattributes-local-materials	CI	main	push	49300503937	3m33s	2026-12-14T13:45:04Z
completed	success	Merge pull request #274 from duwenji/chore/2.105.1	CI	main	push	49295158580	4m52s	2026-12-14T13:17:01Z
completed	success	Merge pull request #273 from duwenji/feat/regional-outside	CI	main	push	49293198515	4m13s	2026-12-14T13:06:48Z
```

`main` に 1 回マージするたびに、CI（`push`）が 1 つ動いています。GitHub Pages をブランチから出しているリポジトリでは、GitHub が自動で用意する **`pages-build-deployment`**（きっかけは `dynamic`）も並びます。platform は Pages をワークフロー **`Pages`** で出すので、`site/` を変えたマージのときだけ、それも並びます（[11-6](06-pages-releases.md)）。

## きっかけごとに、何が試されるか

```mermaid
flowchart TB
    subgraph PR["pull_request"]
        P1["ブランチの先を、いまの main に<br/>マージしたらどうなるか<br/>（refs/pull/番号/merge）"]
    end
    subgraph PUSH["push: branches: [main]"]
        P2["マージしたあとの main そのもの"]
    end
    subgraph TAG["push: tags: ['v*']"]
        P3["タグが指すコミット<br/>（公開する版）"]
    end
```

- **`pull_request`**: ブランチの先そのものではなく、**GitHub がその場で作った「main にマージした姿」** を試します。ブランチを切ったあとに `main` が進んでいても、入れたあとに壊れないかが分かります。ブランチを push し直すたびに動きます
- **`push`（`main`）**: マージしたあとの `main` を、もう一度試します。2 つのプルリクエストを続けてマージすると、片方ずつでは通っても、合わせると壊れることがあるからです
- **`push`（タグ）**: 公開のときだけ。`main` に入ったことと、公開することを分けています（[11-5](05-packages-tags.md)）

## CI を並べる

### 同じところ

Gradle のリポジトリの確かめ方は、ほとんど同じ形です。yorisoi-platform の ci.yml:

```yaml
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
      - name: Test, lint and package
        run: ./gradlew test lint publishToMavenLocal --console=plain
      - name: Keep the reports
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: reports
          path: '**/build/reports/'
```

**取ってくる → 道具をそろえる → 1 つのコマンドで確かめる → 失敗したら報告を残す**、の 4 段です。確かめることを Gradle のタスク 1 行にまとめているので、手元でも同じ 1 行を流せば、CI と同じことを確かめられます。アプリの `check.sh` も、取ってくる（worktree）→ 道具をそろえる（`sdk.dir`・トークン）→ 1 行（`./gradlew test lint assembleRelease`）→ 落ちたらログを残す、の同じ 4 段です。

### 違うところ

| | platform | アプリの 3 つ（手元の `check.sh`） | console |
|---|---|---|---|
| 確かめるコマンド | `test lint publishToMavenLocal` | `test lint assembleRelease` | `tsc -b`・`vitest run`・画面のビルド・validator・`cdk synth` |
| `packages` の権限 | なし（`contents: read` だけ） | 開発者のトークン（`gpr.key`） | `read` |
| `GITHUB_TOKEN` を渡す | 渡さない | Gradle に渡す | validator の Gradle に渡す |
| サービスコンテナ | | | DynamoDB Local |
| `concurrency` | ✅ | なし（手で流す） | なし |
| 失敗時の報告 | `build/reports/` | 手元のログ（`$TEMP/local-ci-<アプリ>-<コミット>.log`） | なし |

読み取れることを挙げます。

- **platform は、ほかのリポジトリの公開物を使わない**。だから `packages` の権限も、トークンを Gradle に渡す必要もありません。権限は要るところにだけ（[11-4](04-tokens.md)）
- **platform は `publishToMavenLocal` まで流す**。公開のワークフローはタグのときしか動かないので、「公開の形（POM など）が作れるか」をふだんの CI で先に確かめています。タグを押してから公開の設定の誤りに気づくのを防げます
- **アプリは `assembleRelease` まで流す**。Play に出すのはリリース版なので、デバッグ版ではなくリリース版が組み立てられるかを確かめます。署名の設定は、鍵のファイルがなければ空になる作り（`signingConfigs.findByName("release")`）なので、鍵を渡さない `check.sh` では署名していない APK ができるだけです（[1-4](../01-kotlin-android/04-signing-apk.md)、[11-4](04-tokens.md)）
- **sanpoguide と tabiguide には、プロンプトの「答え合わせ」のテストがある**。プロンプトの組み立ての結果を、期待のファイル（`src/test/resources/prompt-golden.txt`）と比べるテスト（`PromptGoldenTest`）です。食い違うと、いまの結果を `build/prompt-golden.txt` に書き出します。手元で流すので、そのまま見比べられます

## 細かい書き方

### concurrency: 古い実行を止める

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

同じ `group` の実行が動いている間に新しい実行が始まると、古いほうを止めます。`github.ref` は、プルリクエストなら `refs/pull/<番号>/merge`、`main` なら `refs/heads/main` です。プルリクエストに続けて push したとき、古いコミットの CI を最後まで待つ意味はないので、止めて時間を節約します。

### if: failure(): 落ちたときだけ残す

```yaml
      - name: Keep the reports
        if: failure()
        uses: actions/upload-artifact@v4
```

ふつう、前の手順が失敗すると、あとの手順は飛ばされます。`if: failure()` を付けると、**前が失敗したときだけ** 動きます。ランナーは終わると消えるので、テストの報告（どのテストがなぜ落ちたかの HTML）を **成果物**（artifact）として GitHub に残しておきます。成功したときは残しません。

```sh
gh run download <実行の番号> -R duwenji/yorisoi-platform -n reports
```

で手元に取り出せます。

### キャッシュ

- `gradle/actions/setup-gradle@v4`: Gradle 本体とダウンロードした依存を、次の実行のために取っておく
- `actions/setup-node@v4` の `cache: npm`: npm がダウンロードしたものを取っておく（console）

キャッシュは速くするためのもので、**結果は変えない** はずのものです。キャッシュのせいで結果が変わったと思ったら、Actions の画面の Caches から消して流し直します。

### アクションの版

`actions/checkout@v4` の `@v4` は、そのアクションの版です。`@main` のようにブランチを指すと、作った人の変更がある日突然入ってきます。版を指定し、上げるときは自分で上げます。成功していても出る注意書き（「この版は古い」など）は、[9-4](../09-console/04-ci.md) で見たとおり、ときどき読みます。

### ランナーと時間

`runs-on: ubuntu-latest` は、GitHub が用意する Linux の使い捨てのパソコンです。公開のリポジトリでは無料で使えます。非公開のリポジトリでは、無料のプランだと月ごとに使える時間に上限があります（[GitHub の料金のページ](https://docs.github.com/ja/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions) を見てください）。1 回の時間は、platform の CI がおよそ 4 分、console がおよそ 3〜4 分です。platform と console は公開なので、上限はありません。

非公開のリポジトリで支払いの上限に達すると、実行は 3〜4 秒で `failure` になり、注記に「The job was not started because recent account payments have failed or your spending limit needs to be increased」と出ます。`gh run view <実行の番号> --log-failed` でログが出ないときは、まずこの注記を見ます。アプリの 3 つがワークフローを外して手元で確かめるようにしたのは、これが理由です。

## ハンズオン: CI を落として読む

[11-2](02-pull-requests.md) で作った練習用のリポジトリ（yorisoi-practice）に、小さな CI を入れます。Gradle も Node.js も使わず、シェルだけで試します。

```sh
cd ~/practice/yorisoi-practice
git switch -c feat/ci
mkdir -p .github/workflows
```

`check.sh`（テストの代わり。README に「練習」という言葉があるかを確かめる）:

```sh
#!/bin/sh
set -e
mkdir -p build/reports
grep -c "練習" README.md > build/reports/count.txt
grep -q "練習" README.md
echo "OK"
```

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check
        run: sh check.sh
      - name: Keep the reports
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: reports
          path: build/reports/
```

```sh
sh check.sh                      # 手元で先に流す
git add . && git commit -m "ci: 練習の CI を足す"
git push -u origin feat/ci
gh pr create --fill
gh pr checks --watch
```

緑になったら、わざと落とします。README から「練習」を消して push します。

```sh
sed -i 's/練習/れんしゅう/' README.md
git commit -am "docs: わざと CI を落とす"
git push
gh pr checks --watch
gh run list --limit 3
gh run view <落ちた実行の番号> --log-failed
gh run download <落ちた実行の番号> -n reports && cat count.txt
```

- `--log-failed` で、落ちた手順のログだけが読める
- 成果物の `count.txt` には `0` が入っている。ランナーが消えたあとでも、落ちたときの様子を取り出せる
- 続けて 2 回 push すると、`concurrency` で古い実行が `cancelled` になるのも見られる

確かめたら、README を戻して push し、緑にしてからマージします（`gh pr merge --merge --delete-branch`）。

## つまずきやすいところ

- **`pull_request` は「マージした姿」を試す**: ブランチの先だけ見ると通るのに CI で落ちるときは、`main` 側の変更とぶつかっていないかを見る
- **確かめることは 1 行のコマンドに**: 手元で同じ 1 行を流せる。CI だけでしか分からない失敗を減らせる
- **公開の設定も、ふだんの CI で試す**: タグのときだけ動くワークフローは、壊れていても気づきにくい
- **失敗の報告は成果物に**: ランナーは消える。`if: failure()` と `upload-artifact`
- **アクションは版を指定する**: `@main` にしない
- **非公開のリポジトリの Actions は有料の枠**: アプリの 3 つは `tools/local-ci` で手元で確かめ、結果を `local-ci` の印で PR に残す

## 確認問題

<details>
<summary>問 1. プルリクエストのブランチを切ったあと、<code>main</code> に別の変更が入りました。ブランチを push し直していないのに、CI の結果が変わることがあるのはなぜですか。</summary>

`pull_request` の CI は、ブランチの先そのものではなく、いまの `main` にマージした姿（`refs/pull/<番号>/merge`）を試すからです。流し直すと、新しい `main` とのマージの姿で試されます。

</details>

<details>
<summary>問 2. yorisoi-platform の CI に <code>packages</code> の権限がなく、console の CI には <code>packages: read</code> があるのはなぜですか。</summary>

platform は、ほかのリポジトリが GitHub Packages に公開したものを使わないからです。console の validator は platform のコアとアプリのプロンプト・パックを GitHub Packages から取ってくるので、読み取りの権限が要ります。

</details>

<details>
<summary>問 3. yorisoi-platform の CI が <code>publishToMavenLocal</code> まで流すのはなぜですか。</summary>

公開のワークフローはタグを押したときしか動かないので、公開の設定が壊れていても、ふだんは気づけないからです。ふだんの CI で手元への公開まで流し、公開の形が作れることを先に確かめています。

</details>

<details>
<summary>問 4. <code>if: failure()</code> の手順で、テストの報告を成果物として残すのはなぜですか。</summary>

ランナーは実行が終わると消えるので、残さなければ、テストが落ちた理由の詳しい報告が読めなくなるからです。成功したときは要らないので、失敗したときだけ残します。

</details>

<details>
<summary>問 5. アプリの PR に Actions の CI がありません。マージしてよいかは、何で判断しますか。</summary>

PR の画面の `local-ci` の印です。開発者が手元で `tools/local-ci/check.sh <アプリ> <PR の番号>` を流すと、PR の先頭のコミットで `test lint assembleRelease` を確かめ、結果を commit status として付けます。印が success ならマージしてよい、という判断は Actions の CI と同じです。

</details>

---

前: [11-2 ブランチとプルリクエスト](02-pull-requests.md) ／ 次: [11-4 トークンと権限](04-tokens.md)
