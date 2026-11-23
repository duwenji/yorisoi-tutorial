# 11-6 GitHub Pages と Releases

[目次](../README.md) ＞ 第 11 部 ＞ 11-6

> GitHub Pages の仕組みと最小の使い方は [技術カード: GitHub Pages](../ref/github-pages.md) にあります。

## この章で学ぶこと

- GitHub Pages で、リポジトリの決めたフォルダだけを Web に出す仕組み
- ブランチから出す方法（`_config.yml` の `exclude`・`include`）と、ワークフローで出す方法の違い
- アプリのリポジトリが非公開でも、ストアに出すページを公開の場所に置く理由
- Play に出したプライバシーポリシーの URL を変えるときにすること
- GitHub Releases は何をするもので、散策ガイドがなぜ使っていないのか

## Pages で何を出しているか

アプリのリポジトリ（yorisoi-sanpoguide・yorisoi-cycleguide）は非公開です。無料のプランでは、非公開のリポジトリの Pages は使えません。そこで、ストアから散策者がたどるページだけを、公開のリポジトリ **yorisoi-platform の `site/`** に置き、Pages で出しています。

| ページ | URL | 使い道 |
|---|---|---|
| 散策ガイドの紹介 | https://duwenji.github.io/yorisoi-platform/sanpoguide/ | Play の「ウェブサイト」の欄（[10-3](../10-play/03-console.md)） |
| 散策ガイドのプライバシーポリシー | https://duwenji.github.io/yorisoi-platform/sanpoguide/privacy-policy | Play の「プライバシーポリシー」の欄と、データ削除用の URL |
| サイクルガイドの紹介・プライバシーポリシー | `…/cycleguide/`・`…/cycleguide/privacy-policy` | 同じ |
| フォアグラウンドサービスの申告の動画 | `…/sanpoguide/foreground-service-demo.mp4` など | Play の申告の動画の欄 |

```text
yorisoi-platform/
├── .github/workflows/pages.yml   … site/ を組み立てて Pages に出す
├── docs/                         … 方針・要件・契約（Web には出さない）
└── site/
    ├── _config.yml
    ├── index.html
    ├── sanpoguide/   index.html・privacy-policy.md・foreground-service-demo.mp4
    └── cycleguide/   index.html・privacy-policy.md・foreground-service-demo.mp4
```

プライバシーポリシーの正本はこの `site/` の Markdown です。アプリのリポジトリの文書（`play-console.md` など）は、ここを指しています。

## ブランチから出すか、ワークフローで出すか

Pages の出し方は 2 つあります。

| 出し方 | 設定 | 出る範囲 |
|---|---|---|
| ブランチから（`build_type` が `legacy`） | 「Deploy from a branch」で `main` と `/`・`/docs` のどちらかを選ぶ | そのフォルダの全部。出したくないものは `_config.yml` の `exclude` で外す |
| ワークフローで（`build_type` が `workflow`） | 「GitHub Actions」を選び、組み立てて出すワークフローを置く | ワークフローが組み立てたものだけ |

ブランチから出す方法では、`/` か `/docs` しか選べません。platform の `docs/` には方針や契約の文書がたくさんあり、それらは GitHub のリポジトリの画面で読むものです。`docs/` を出して `exclude` で外していく作りにすると、あとから足した文書が勝手に Web に出るおそれがあります。そこで platform は **ワークフローで `site/` だけを組み立てて出す** 作りにしています。

[.github/workflows/pages.yml](https://github.com/duwenji/yorisoi-platform/blob/main/.github/workflows/pages.yml) の要点:

```yaml
on:
  push:
    branches: [main]
    paths: ["site/**", ".github/workflows/pages.yml"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/jekyll-build-pages@v1
        with:
          source: ./site
          destination: ./_site
      - uses: actions/upload-pages-artifact@v3
  deploy:
    needs: build
    environment: github-pages
    steps:
      - uses: actions/deploy-pages@v4
```

```mermaid
flowchart LR
    M["main の site/"] --> J["Jekyll<br/>（jekyll-build-pages）"]
    C["site/_config.yml"] --> J
    J --> A["成果物<br/>（upload-pages-artifact）"]
    A --> D["deploy-pages"]
    D --> S["duwenji.github.io/yorisoi-platform/"]
```

| 部分 | 意味 |
|---|---|
| `paths` | `site/` かワークフローを変えたときだけ動く。`docs/` の変更では動かない |
| `workflow_dispatch` | 手で動かせる（`gh workflow run Pages`）。Pages の設定より先にマージして失敗したときに出し直せる |
| `pages: write`・`id-token: write` | Pages に出すための権限。`GITHUB_TOKEN` の既定は `read` なので、ここで足す（[11-4](04-tokens.md)） |
| `source: ./site` | Jekyll が組み立てるのは `site/` だけ |

`site/_config.yml` は、出すものが `site/` だけなので `exclude` も `include` も要りません。

```yaml
title: yorisoi
lang: ja
theme: jekyll-theme-primer
defaults:
  - scope: { path: "" }
    values: { layout: default }
```

Pages をワークフローで出す設定にするのは 1 回だけです（リポジトリの Settings → Pages で「GitHub Actions」を選んでも同じ）。

```sh
gh api -X POST repos/duwenji/yorisoi-platform/pages -f build_type=workflow
```

実際に確かめると:

```sh
b=https://duwenji.github.io/yorisoi-platform
for p in "" sanpoguide/ sanpoguide/privacy-policy cycleguide/privacy-policy sanpoguide/foreground-service-demo.mp4 docs/README; do
  curl -s -o /dev/null -w "%{http_code} %{content_type} /$p\n" "$b/$p"
done
```

```text
200 text/html; charset=utf-8 /
200 text/html; charset=utf-8 /sanpoguide/
200 text/html; charset=utf-8 /sanpoguide/privacy-policy
200 text/html; charset=utf-8 /cycleguide/privacy-policy
200 video/mp4 /sanpoguide/foreground-service-demo.mp4
404 text/html; charset=utf-8 /docs/README
```

`privacy-policy.md` は `privacy-policy.html` に組み立てられ、`.html` を付けずに開けます。`docs/` は出ていません。動画が `video/mp4` で返るので、Play の審査の人はブラウザでそのまま再生できます（GitHub のファイルのページはダウンロードになり、非公開のリポジトリなら開けもしません）。

紹介のページ [site/sanpoguide/index.html](https://github.com/duwenji/yorisoi-platform/blob/main/site/sanpoguide/index.html) は、先頭に Jekyll の設定（front matter）を持つ HTML です。

```html
---
layout: default
title: 散策ガイド
---
<h1>散策ガイド</h1>
…
<p>詳しくは<a href="privacy-policy">プライバシーポリシー</a>をご覧ください。</p>
```

`href="privacy-policy"` は、今のページ（`/yorisoi-platform/sanpoguide/`）からの相対の場所なので、`/yorisoi-platform/sanpoguide/privacy-policy` を指します。`/privacy-policy` のように `/` で始めると `duwenji.github.io/privacy-policy`（別のサイト）を指してしまいます。サイトの根からの場所を書きたいときは、Jekyll の `{{ '/sanpoguide/privacy-policy' | relative_url }}` を使うと、サイトの場所（`/yorisoi-platform`）を前に付けてくれます。

## URL を変えるとき

プライバシーポリシーの URL は、Play Console に登録してあり、ストアの掲載ページから散策者がたどります。ファイルの置き場所や名前、リポジトリの名前や見える範囲を変えると、URL が変わるか開けなくなるので、次を一緒に行います。

1. **新しい場所で出す**: 上の `curl` で、新しい URL が 200、出したくないページが 404 か確かめる
2. **Play の登録を直す**:

   | 登録 | 直し方 |
   |---|---|
   | データ削除用の URL | データ セーフティの CSV（`node tools/play.mjs data-safety docs/operations/play-data-safety.csv`。[10-4](../10-play/04-api.md)） |
   | 連絡先のウェブサイト | `node tools/play.mjs edit --contact --commit`（`play-console.md` の URL を送る） |
   | プライバシーポリシー・申告の動画 | API がないので Play Console の画面で入れ直す |

3. **古い URL から転送する（出せるなら）**: 同じサイトの中でファイルを動かしただけなら、動かしたファイルの front matter に `redirect_from: ["/古い場所.html"]` を書くと、`jekyll-redirect-from`（`_config.yml` の `plugins` に足す）が転送のページを作る。転送は URL の `#` から後ろ（節へのリンク）を引き継がないので、節を指す URL は登録し直す

散策ガイドとサイクルガイドは、リポジトリを非公開にして古いサイトそのものが止まったので、転送は作れませんでした。新しい URL を Play に登録し直しています。

リポジトリの名前を変えるときも、Pages の URL が変わるので同じです（[11-1](01-git-and-repos.md)）。

プライバシーポリシーの **中身** を変えるとき（たとえば外に送る情報を足したとき）の順番は、[10-3](../10-play/03-console.md) で見ました。アプリの PR と別に、platform の `site/` を直す PR を先にマージします。Pages は `main` に入ると 1 分ほどで出ます。

## Releases

**GitHub Releases** は、タグに、説明の文章と、配るファイル（APK・zip など）を付けて出す仕組みです。

```mermaid
flowchart LR
    T["タグ v1.0.0"] --> R["リリース<br/>説明 ＋ ファイル"]
    R --> D["だれでもダウンロード"]
```

散策ガイドは、Releases を **使っていません**。

```sh
gh api repos/duwenji/yorisoi-sanpoguide/releases --jq length
```

```text
0
```

| 届けるもの | 届け方 | Releases を使わない理由 |
|---|---|---|
| アプリ | Google Play（[第 10 部](../10-play/02-tracks.md)） | Play が署名・更新・段階的な公開・テスターの管理をする。Releases に APK を置くと、Play を通らない入れ方ができてしまい、Play Integrity（[10-5](../10-play/05-integrity.md)）や更新の仕組みから外れる |
| コア・キット・プロンプト・パック | GitHub Packages（[11-5](05-packages-tags.md)） | 使う側は Gradle で版を指定して取る。説明はプルリクエストにある |

Releases が役に立つのは、たとえば「Play を使わずに配るツール」や「人が手でダウンロードするファイル」がある場合です。そのときは、タグを押すワークフローで、組み立てたファイルを `gh release create <タグ> <ファイル>` で付けるのが定番です。

> **下書き（Draft）のリリース** は、公開するまでタグを作りません。リポジトリを読める人にも見えず、ファイルだけが残ります。使わなくなった下書きは、`gh release delete <タグ> --yes` で消しておきます。

## ハンズオン: 練習用のリポジトリで Pages を出す

[11-2](02-pull-requests.md) の練習用のリポジトリ（公開）で、ブランチから出す方法を試し、`docs/` から 1 ページだけを出します。

```sh
cd ~/practice/yorisoi-practice
git switch main && git pull
mkdir -p docs
```

`docs/_config.yml`:

```yaml
title: 練習
exclude: ["*.md"]
include: ["hello.md"]
theme: jekyll-theme-primer
defaults:
  - scope: { path: "" }
    values: { layout: default }
```

| 行 | 意味 |
|---|---|
| `exclude: ["*.md"]` | Markdown はすべて出さない |
| `include: ["hello.md"]` | ただし `hello.md` だけは出す。`include` はファイルの名前で当てはめるので、フォルダの中にあっても当たる |
| `theme: jekyll-theme-primer` | GitHub が用意している見た目 |
| `defaults` の `layout: default` | すべてのページに、そのテーマの枠（見出し・タイトル）を付ける |

**「全部出して、隠したいものを外す」ではなく、「全部外して、出したいものだけ戻す」** 書き方です。あとから `docs/` に文書を足しても、勝手に Web に出ることはありません。

`docs/hello.md` と、出さないつもりの `docs/notes.md` を置きます。

```sh
printf '# こんにちは\n\nPages の練習です。\n' > docs/hello.md
printf '# メモ\n\nこれは出さない。\n' > docs/notes.md
git add docs && git commit -m "docs: Pages の練習" && git push
```

Pages を有効にします（リポジトリの Settings → Pages で「Deploy from a branch」「main」「/docs」を選んでも同じです）。

```sh
gh api -X POST repos/{owner}/yorisoi-practice/pages \
  -f "source[branch]=main" -f "source[path]=/docs"
gh run list --limit 2      # pages build and deployment が動く
```

1 分ほど待ってから確かめます。

```sh
owner=$(gh api user --jq .login)
for p in hello notes; do
  curl -s -o /dev/null -w "%{http_code} /$p\n" "https://$owner.github.io/yorisoi-practice/$p"
done
```

`/hello` が 200、`/notes` が 404 になれば、`exclude`・`include` のとおりです。`include` から `hello.md` を外して push すると、`/hello` も 404 になることを確かめてみてください。

練習が終わったら、練習用のリポジトリは消してかまいません（`gh repo delete yorisoi-practice --yes`。`gh auth refresh -s delete_repo` で消す権限を足す必要があります）。

## つまずきやすいところ

- **非公開のリポジトリでは Pages を使えない（無料のプラン）**: ストアから開くページは公開のリポジトリに置く
- **出すフォルダを決める**: ブランチから出すなら `exclude`・`include` で絞り、ワークフローで出すなら組み立てるフォルダを `site/` のように分ける
- **ワークフローで出すなら、先に Pages の設定を「GitHub Actions」に**: 設定の前に動いたワークフローは失敗するので、`gh workflow run Pages` で出し直す
- **サイトの中のリンクは相対か `relative_url`**: プロジェクトのサイトは `/<リポジトリ>/` の下にある
- **Play に登録した URL を変えるときは、登録の直しを一緒に**: API で直せるもの（データ削除用の URL・ウェブサイト）と、画面で直すもの（プライバシーポリシー・申告の動画）がある
- **アプリは Releases で配らない**: Play を通らない入れ方を作らない
- **使わない下書きのリリースは消す**: ファイルが残り続ける

## 確認問題

<details>
<summary>問 1. platform は、なぜ <code>docs/</code> をブランチから出さず、ワークフローで <code>site/</code> だけを出しているのですか。</summary>

`docs/` には方針・要件・契約の文書がたくさんあり、Web に出す必要がないからです。ブランチから出す方法では `/` か `/docs` しか選べず、`exclude` で外し忘れた文書が出るおそれがあります。ワークフローで `site/` だけを組み立てれば、`docs/` に何を足しても Web には出ません。

</details>

<details>
<summary>問 2. アプリのプライバシーポリシーを、アプリのリポジトリではなく platform に置いているのはなぜですか。</summary>

アプリのリポジトリは非公開で、無料のプランでは Pages を使えないからです。ストアから散策者がたどるページは、だれでも開ける場所に置く必要があります。

</details>

<details>
<summary>問 3. <code>site/sanpoguide/index.html</code> のリンクを <code>href="/privacy-policy"</code> と書くと、どこを指しますか。</summary>

`https://duwenji.github.io/privacy-policy` です。プロジェクトのサイトは `https://duwenji.github.io/yorisoi-platform/` の下にあるので、別の場所を指してしまいます。`href="privacy-policy"`（今のページからの相対）か `relative_url` を使います。

</details>

<details>
<summary>問 4. 署名した APK を GitHub Releases にも置いておくと便利そうです。散策ガイドがそうしないのはなぜですか。</summary>

Play を通らない入れ方ができてしまうからです。Play の更新の仕組みや段階的な公開から外れ、Play から入れた本物のアプリかを確かめる Play Integrity の判定も通りません。アプリは Play で届けます。

</details>

---

前: [11-5 GitHub Packages とタグ](05-packages-tags.md) ／ [目次へ戻る](../README.md)
