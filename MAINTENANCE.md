# チュートリアルの見直し手順

このチュートリアルは、yorisoi-platform・yorisoi-sanpoguide・yorisoi-console の `main` と、5-5 で読む yorisoi-cycleguide の `main` を追いかけます。コミットに固定しないので、コードが変わると説明が古くなります。次の手順で定期的に見直してください。

## いつ見直すか

- 月に 1 回
- 次のような大きな変更が `main` に入ったとき
  - platform の契約書（API-SECRET-MESSAGES・API-CHANNEL-LIST・API-CHANNEL-PACKAGE・API-MATERIALS・API-AI-RELAY）や、console の管理 API（console API-001）・データモデル（console DM-001）の版が上がった
  - パッケージ・モジュール・Lambda を足した、消した、名前を変えた
  - console の `infra/` でスタックや部品を足した、消した（8-1 のサービスの一覧と図を見直す。下の手順 8）
  - 依存ライブラリの大きな更新（Kotlin・AGP・Compose BOM・TypeScript・CDK・React など）

## 手順

### 1. 前回からの変更を一覧する

[README.md](README.md) の「照合したコミット」から今の `main` までの差分を見ます。

```sh
cd ../yorisoi-platform && git pull && git log --oneline a7384ca..main
cd ../yorisoi-sanpoguide && git pull && git log --oneline 570d679..main
cd ../yorisoi-console && git pull && git log --oneline acea8db..main
cd ../yorisoi-cycleguide && git pull && git log --oneline e8de2d5..main
```

ファイル名だけを見るなら `git diff --stat <前回>..main` が便利です。

### 2. リンク切れを探す

チュートリアルが参照しているファイルが今もあるかを確かめます。

```sh
cd ../yorisoi-tutorial
for md in $(find . -name '*.md'); do
  dir=$(dirname "$md")
  grep -oE '\]\([^)#]+' "$md" | sed -E 's/^\]\(//' | grep -v '^http' | while read -r p; do
    [ -e "$dir/$p" ] || echo "$md: 見つからない $p"
  done
done
```

チュートリアルの中の章どうしのリンクも、同じスクリプトで確かめられます。

見つからないものは、移動先を探してリンクを直します。

### 3. 名前を挙げた関数・型が今もあるか確かめる

本文で挙げた関数名・型名（例: `verifyChannelList`、`ProviderDocuments.channelList`、`signChannelList`）で検索し、なくなっていたり意味が変わっていたりしないかを見ます。

```sh
grep -rn "fun channelList\|export function verifyChannelList\|export async function signChannelList" \
  ../yorisoi-platform ../yorisoi-sanpoguide ../yorisoi-cycleguide ../yorisoi-console --include=*.kt --include=*.ts
```

### 4. 引用したコードを照合する

本文に貼ったコードの断片は、元のコードと食い違っていないか目で比べます。食い違っていたら、説明の要点が変わったかどうかで判断します。

- 要点が同じ（名前の変更、引数の追加など）: 断片を今のコードに合わせる
- 要点が変わった（仕組みそのものの変更）: 本文から書き直す

### 5. ハンズオンを実際に流す

各部のハンズオンを、書いてあるとおりに実行します。出力の例が変わっていたら差し替えます。

### 6. 技術カードの版を確かめる

依存ライブラリの版が上がっていたら、該当する技術カード（`ref/`）の「版と公式ドキュメント」の表を直し、「最小の使い方」が今の版でも動くかを確かめます。AWS のサービスは、上限（例: KMS の Sign は 4,096 バイト）や料金が変わることがあるので、公式ドキュメントと料金のページも見直します。

```sh
cd ../yorisoi-platform && git diff a7384ca..main -- '*.gradle.kts' gradle/
cd ../yorisoi-sanpoguide && git diff 570d679..main -- '*.gradle.kts' gradle/
cd ../yorisoi-console && git diff acea8db..main -- '**/package.json'
cd ../yorisoi-cycleguide && git diff e8de2d5..main -- '*.gradle.kts' gradle/
```

### 7. GitHub の設定とワークフローを確かめる

第 11 部は、ワークフローのファイルと、GitHub の上の設定（コードの外にあるもの）を説明しています。ワークフローの差分と、設定の今の値を見ます。

```sh
cd ../yorisoi-platform && git diff a7384ca..main -- .github/ .gitattributes .gitignore site/_config.yml
cd ../yorisoi-sanpoguide && git diff 570d679..main -- .github/ .gitattributes .gitignore
cd ../yorisoi-console && git diff acea8db..main -- .github/ .gitattributes .gitignore
cd ../yorisoi-cycleguide && git diff e8de2d5..main -- .github/ .gitattributes .gitignore

for r in yorisoi-platform yorisoi-sanpoguide yorisoi-console yorisoi-cycleguide; do
  echo "== $r"
  gh api repos/duwenji/$r --jq '{visibility,delete_branch_on_merge}'
  gh api repos/duwenji/$r/actions/permissions/workflow --jq .default_workflow_permissions
  gh api repos/duwenji/$r/actions/secrets --jq '[.secrets[].name]|join(",")'
  gh api repos/duwenji/$r/pages --jq .html_url
done
gh api repos/duwenji/yorisoi-platform/rulesets --jq length
gh api repos/duwenji/yorisoi-sanpoguide/releases --jq length
```

次のどれかが変わっていたら、11-1・11-2・11-3・11-4・11-6 の該当する節を直します。

- 見える範囲（公開は yorisoi-platform だけ）
- 既定の権限が `read`
- シークレットは console の `PACKAGES_TOKEN` だけ
- Pages（platform だけ、ワークフローで `site/` を出す。アプリのリポジトリは 404）
- ルールセットが 0（非公開のリポジトリは無料のプランでは API が 403 を返すので、公開の platform だけを見る）
- リリースが 0

### 8. 生成した AWS の図をコピーし直す

8-1 の図（`08-aws/images/`）は、yorisoi-console の `docs/design/diagrams/` のコピーです。console の図が描き直されていたら、コピーし直します。`infra/` が変わったのに図が描き直されていなければ、console の図（`npm run diagrams -w infra`）が古いので、先に console で描き直してもらいます。

```sh
cd ../yorisoi-console && git diff --stat acea8db..main -- docs/design/diagrams/ infra/lib/ infra/bin/
cp ../yorisoi-console/docs/design/diagrams/*.png ../yorisoi-tutorial/08-aws/images/
```

部品が増えたり減ったりしていたら、8-1 の図の下の説明とサービスの一覧も直します。

### 9. 記録を更新する

[README.md](README.md) の「最後に照合した日」と「照合したコミット」を更新します。

## 書くときの決まり

- 場所は **ファイルと関数の名前** で示す。行番号は書かない（すぐずれるため）
- コードの断片は、説明に要る部分だけを短く引用する。省いたところは `// …` と書く
- 契約書の決定事項（P-1、V-03 など）を引くときは、番号も添える。読者が元の文書で根拠をたどれるようにする
- 未実装の機能に触れるときは、各リポジトリの文書にならって 🚧 を付ける
- 人の呼び方は yorisoi-platform の [関係者と共通用語](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/roles-and-vocabulary.md) に従う（散策者・チャンネル提供者・素材提供者・運営、リスト・リストID）。コードや JSON の名前（`publisher`・`producer`・`provider`）はそのまま書き、地の文の呼び方とは分ける。プロンプトやコミットのメッセージを引用するときは、元の言葉（「利用者」など）のまま写す
