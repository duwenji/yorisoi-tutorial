# 9-6 画面でチャンネルを作る

[目次](../README.md) ＞ 第 9 部 ＞ 9-6

## この章で学ぶこと

- チャンネル・素材集を、手元で ZIP を作らずに画面のフォームで作る仕組み（console [DES-014](https://github.com/duwenji/yorisoi-console/blob/main/docs/design/DES-014-package-editor.md)）
- 作りかけを **下書き** としてサーバーに預ける形と、サーバーが中身を見ない理由
- ブラウザの中で ZIP を読み書きする（fflate）
- 入れ子の JSON を、元を書き換えずに直す（`setIn`）
- 2 つのタブで同じ下書きを直したときに、あとの保存が前の保存を消さない仕組み（`If-Match` と版）
- 画面の確認と、下書きのままの機械審査の分担

## なぜ画面で作るのか

チャンネル提供者は、もともと `channel.json`・`prompts/`・`resources/` を手元でそろえて ZIP にし、申請の画面に渡していました（[5-2](../05-station-format/02-package-format.md)）。JSON の項目・文字数・ファイルの置き場所の決まりを手で守るのは難しく、申請してから機械審査で落ちる、を繰り返しがちです。

そこで管理システムに、パッケージをフォームで作る画面を足しました。手順は運営の手引き [editor-guide.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/manual/editor-guide.md)（画像つき）にあります。この章では、その裏側を読みます。

```mermaid
flowchart LR
    subgraph B["ブラウザ（web/src/editor/）"]
        F["フォーム"] --> D["Draft<br/>（manifest・files・listing・icon）"]
        D -->|"packDraft"| Z["下書きの ZIP"]
        D -->|"packageZip ＋ 署名（9-3）"| P["申請するパッケージ"]
        D -->|"check"| C["画面の確認"]
    end
    Z -->|"PUT …/draft<br/>If-Match"| API["管理 API<br/>drafts.ts"]
    API --> S3["S3（下書き）"]
    API -->|"POST …/draft/check"| V["機械審査の Lambda<br/>（どの署名も通す）"]
    P -->|"今までの申請"| SUB["申請 → 機械審査 → 運営の審査"]
```

## 下書きの形: 中身を見ない ZIP

決めたことの要は R-1〜R-3 です。

| No. | 決めたこと |
|---|---|
| R-1 | 編集と ZIP の組み立ては **ブラウザ** で行う。サーバーは下書きを、中身を見ずに預かるだけ |
| R-2 | 下書きは **署名前の中身だけ**。`signature.json` は入れない。鍵のファイルと合言葉も入れない |
| R-3 | 下書きは ZIP 1 つ。`package/` の下にパッケージのファイル、`draft.json` に申請の入力（説明・タグ・地域）、`icon.png`。3MB まで |

署名はもともとブラウザの中でしていました（[9-3](03-keys-in-browser.md)）。だから ZIP もブラウザで作れば、サーバーに「ZIP を組み立てる」仕事を足さずに済みます。下書きに鍵を入れないので、もし下書きが漏れても、それで署名はできません。

[draft.ts](https://github.com/duwenji/yorisoi-console/blob/main/web/src/editor/draft.ts):

```ts
export interface Draft {
  kind: Kind;
  manifest: Json;
  /** The package's other files, by their path in the package (prompts/…, resources/…). */
  files: Record<string, Uint8Array>;
  listing: Listing;
  icon?: Uint8Array;
}

/** The draft as the console stores it. */
export function packDraft(d: Draft): Uint8Array {
  const entries: Record<string, Uint8Array> = { [PACKAGE + MANIFEST[d.kind]]: text(d.manifest), 'draft.json': text(d.listing) };
  for (const [path, bytes] of Object.entries(d.files)) entries[PACKAGE + path] = bytes;
  if (d.icon) entries['icon.png'] = d.icon;
  return zipSync(entries, { level: 6 });
}

/** The package to sign, export or show the AI: the manifest and the files, unsigned. */
export function packageZip(d: Draft): Uint8Array {
  return zipSync({ [MANIFEST[d.kind]]: text(d.manifest), ...d.files }, { level: 6 });
}
```

- ZIP の読み書きは **fflate**（`zipSync`・`unzipSync`）です。ブラウザでも Node.js でも動く小さなライブラリで、`{ 名前: バイト列 }` の表を渡すと ZIP のバイト列が返ります
- 同じ `Draft` から、預ける形（`packDraft`）と申請する形（`packageZip`）の 2 つを作ります。申請する形には `package/` も `draft.json` も付きません。アプリに届くのはこちらだけです
- `manifest` は型を決めない **ただの JSON のオブジェクト** のまま持ちます（`Json = Record<string, unknown>`）。画面がまだ編集できない項目も、読み込んだまま捨てずに書き戻せるからです（R-11）。形式が新しくなっても、画面の対応が追いつくまで項目が消えません

下書きの始め方は 3 つあります。空から（`blankChannel`）、過去の自分の申請から、手元の ZIP から（どちらも `fromPackage`）。`fromPackage` は、ZIP に `signature.json` があれば捨てます（R-2）。

## 入れ子の JSON を、元を書き換えずに直す

フォームの 1 つの欄は、`channel.json` の中の 1 つの場所に対応します。たとえば「休憩の一言をする」は `talk.events.rest` です。React の状態は **書き換えずに、新しい値を作って渡す** のが決まりでした（[9-1](01-react-vite.md) の `useState`）。入れ子の深い場所を直すたびに、それを手で書くのは大変です。そこで小さな関数を用意しています。

```ts
/** A copy of [obj] with [value] at [path]; `undefined` removes the field. Missing objects are made. */
export function setIn<T>(obj: T, path: (string | number)[], value: unknown): T {
  if (path.length === 0) return value as T;
  const [key, ...rest] = path;
  const base = (typeof obj === 'object' && obj !== null ? obj : typeof key === 'number' ? [] : {}) as Record<string | number, unknown> | unknown[];
  const copy = (Array.isArray(base) ? [...base] : { ...base }) as Record<string | number, unknown>;
  const next = setIn(copy[key!], rest, value);
  if (next === undefined && !Array.isArray(copy)) delete copy[key!];
  else copy[key!] = next;
  return copy as T;
}

export const withManifest = (d: Draft, path: (string | number)[], value: unknown): Draft => ({ ...d, manifest: setIn(d.manifest, path, value) });
```

- 道筋（`path`）を 1 段ずつたどり、**通った段だけ** を写して（`[...base]`・`{ ...base }`）、最後の段に値を置きます。通らなかった枝は、元のオブジェクトをそのまま共有します
- `undefined` を置くと、その項目を消します。空にした欄が `"rest": null` のような余計な項目として残らないように
- 道筋の途中がなければ作ります。次の段が数（配列の位置）なら配列を、文字ならオブジェクトを

画面からは `setDraft(withManifest(draft, ['talk', 'events', 'rest'], false))` のように使います。新しいオブジェクトが渡るので、React は「変わった」と分かって描き直します。元を書き換えてしまうと、React は前と同じオブジェクトだと思い、画面が変わらないことがあります。

## 2 つのタブで直しても消えない: If-Match

下書きはサーバーにあるので、2 つのタブ（や 2 台のパソコン）で同じ下書きを開けます。A で直して保存し、そのあと古いままの B で保存すると、A の直しが消えてしまいます。これを防ぐのが **版（`rev`）と `If-Match`** です（API-001 C-8）。

[draft-api.ts](https://github.com/duwenji/yorisoi-console/blob/main/web/src/editor/draft-api.ts):

```ts
/** Saves over [rev] (undefined for the first save, API-001 C-28) and returns the summary. */
export async function saveDraft(auth: Auth, kind: Kind, id: string, zip: Uint8Array, rev: number | undefined): Promise<Schemas['Draft']> {
  const res = await send(auth, base(kind, id), {
    method: 'PUT',
    headers: { 'Content-Type': 'application/zip', ...(rev === undefined ? { 'If-None-Match': '*' } : { 'If-Match': `"${rev}"` }) },
    body: new Blob([new Uint8Array(zip)], { type: 'application/zip' }),
  });
  return (await res.json()) as Schemas['Draft'];
}
```

- 読み込んだとき、サーバーは版を `ETag` で返します。ブラウザはそれを覚えておき、保存のときに `If-Match: "3"`（「版 3 の上に保存したい」）を付けます
- 初めての保存は `If-None-Match: *`（「まだ何もないはず」）
- サーバーの版が違えば、`412 precondition_failed` で断ります。画面は「ほかの人が先に変更しました。読み込み直してから、もう一度操作してください。」と出します（`web/src/api.ts` のエラーの文）

サーバーの側（[drafts.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/console/drafts.ts) の `putDraft`）は、DynamoDB の **条件つきの書き込み** で、この判定を確実にします。

```ts
await deps.drafts.put(key, bytes);
const item: Item = { PK: t.pk, SK: 'DRAFT', type: 'draft', key, /* … */ rev: (rev ?? 0) + 1 };
try {
  await guarded(() => deps.db.send(new PutCommand({
    TableName: deps.table, Item: item,
    ConditionExpression: first ? 'attribute_not_exists(PK)' : 'rev = :rev',
    ...(first ? {} : { ExpressionAttributeValues: { ':rev': rev } }),
  })));
} catch (e) {
  await deps.drafts.remove(key).catch(() => undefined);
  throw e;
}
if (existing) await deps.drafts.remove(String(existing.key)).catch(() => undefined);
```

- 先に読んで版を比べるだけでは足りません。比べてから書くまでの間に、別の保存が割り込めるからです。`ConditionExpression: 'rev = :rev'` は、**書く瞬間に** DynamoDB が版を確かめ、違えば書きません（[技術カード: DynamoDB](../ref/dynamodb.md)）
- 中身の ZIP は S3 に、毎回 **新しい名前** で置きます（`drafts/ch/{id}/{ULID}.zip`）。項目（DynamoDB）が新しい名前を指せたら、古い ZIP を消します。条件で負けたら、置いたばかりの新しい ZIP を消します。だから項目は、いつも中身のそろった ZIP を 1 つだけ指します
- 下書きは 180 日で消えます（`ttl`、[8-5](../08-aws/05-dynamodb.md) の TTL）

このやり方を **楽観的な排他制御** と呼びます。「たぶん誰も同時には直さない」と考えて鍵（ロック）は取らず、ぶつかったときだけ断ります。1 アカウント 1 人で使う下書きには、これで十分です。

## 確かめるのは 2 段

申請してから機械審査で落ちると、1 日の申請の数を使ってしまいます。そこで、確かめる場所を 2 つ用意しています。

| どこで | 何を | いつ |
|---|---|---|
| ブラウザ（[check.ts](https://github.com/duwenji/yorisoi-console/blob/main/web/src/editor/check.ts) の `check`） | フォームで分かる決まり: ID の形、文字数、スロットに書けない文（URL など）、素材とファイルの対応、画像の形式と大きさ、署名すると 2MB を超えないか | 入力のたびに |
| 機械審査の Lambda（下書きのまま） | アプリと同じ `core-format` の確認すべて（[8-8](../08-aws/08-kotlin-lambda.md)）、素材集の照合 | 「審査を試す」を押したとき（1 日 50 回まで） |

画面の確認は、機械審査を置き換えるものではありません。コメントのとおり、"this only keeps a submission from using the day's count to find these"（申請の数を使って、これらを見つけずに済むようにするだけ）です。最後に判定するのは、いつも機械審査です。

下書きのままの機械審査は、まだ署名していない下書きを確かめます。そこで Lambda は、下書きから申請と同じ形のパッケージを組み立て（`Draft.forReview`）、**どの署名も通す確認**（`Draft.ACCEPT_ANY`）を `MachineReview.review` に渡します（[8-8](../08-aws/08-kotlin-lambda.md) の `verifier`）。署名以外は、申請のときとまったく同じ判定です。下書きが使う素材集の署名は、ふだんどおり確かめます。

## ハンズオン: 元を書き換えるとどうなるか

`setIn` が「通った段を写す」のをやめると、何が起きるかを見ます。

### 1. テストを流す

```sh
cd ../yorisoi-console
npx vitest run web/test/editor.test.ts
```

```
 Test Files  1 passed (1)
      Tests  13 passed (13)
```

[editor.test.ts](https://github.com/duwenji/yorisoi-console/blob/main/web/test/editor.test.ts) には、下書きの ZIP の往復（画面が編集しない項目も残る）、署名を捨てて読み込む、空にした文と使われなくなったファイルを消す、入れ子の項目を直す、のテストと、画面の確認（暦の種類・準備役・スロットに書けない文・素材とファイルの対応・素材集）のテストがあります。

### 2. 写すのをやめる

[draft.ts](https://github.com/duwenji/yorisoi-console/blob/main/web/src/editor/draft.ts) の `setIn` の、写す行を、元をそのまま使う行に変えます。

```ts
  // const copy = (Array.isArray(base) ? [...base] : { ...base }) as Record<string | number, unknown>;
  const copy = base as Record<string | number, unknown>;
```

もう一度流します。

```
 × sets and reads nested fields without touching the others
AssertionError: expected { spot: true, rest: false } to deeply equal { spot: true }
      Tests  1 failed | 12 passed (13)
```

テストは、`setIn(m, ['talk', 'events', 'rest'], false)` のあとで、**元の** `m.talk.events` が `{ spot: true }` のままかを確かめています。写さないと、元のオブジェクトに `rest: false` が書き込まれてしまいます。画面では、前の状態と新しい状態が同じオブジェクトになり、React が変化に気づかない、元に戻す（やり直す）ための前の状態も壊れる、という形で現れます。

### 3. 元に戻す

```sh
git checkout -- web/src/editor/draft.ts
git status
```

`git status` に何も出なければ、元どおりです。

## つまずきやすいところ

- **鍵を下書きに入れない**: 下書きはサーバーに預けるものです。署名に要るもの（鍵のファイル・合言葉）は、申請のときだけブラウザで使います
- **知らない項目を捨てない**: 画面が型で決めた項目だけを書き戻すと、画面が対応していない項目が保存のたびに消えます。JSON はオブジェクトのまま持ち、直した場所だけを差し替えます
- **読んでから比べるだけでは、同時の保存を防げない**: 版の確認は、書く瞬間にデータベースにさせます（条件つきの書き込み）
- **画面の確認は目安**: 最後に判定するのは機械審査です。画面の確認を厳しくしすぎて、機械審査が通すものを画面が止めないようにします

## 確認問題

<details>
<summary>問 1. 下書きを預かるサーバーは、なぜ ZIP の中身を確かめないのですか。</summary>

編集と ZIP の組み立てをブラウザで行うと決めたからです（R-1）。サーバーは、大きさ（3MB）と ZIP であることだけを確かめて預けます。中身の決まりは、画面の確認と、下書きのままの機械審査（アプリと同じ `core-format`）が確かめます。サーバーに同じ確認を 3 つ目として書くと、食い違いの元になります。

</details>

<details>
<summary>問 2. タブ A で下書き（版 3）を保存して版 4 になりました。そのあと、版 3 を開いたままのタブ B で保存するとどうなりますか。</summary>

B は `If-Match: "3"` を付けて送るので、サーバーの版（4）と合わず、`412 precondition_failed` で断られます。A の保存は消えません。B は読み込み直して、版 4 の上で直します。

</details>

<details>
<summary>問 3. 過去の申請から下書きを始めると、<code>signature.json</code> はどうなりますか。</summary>

捨てます（`fromPackage`、R-2）。中身を直せば署名は合わなくなりますし、下書きは署名前の中身だけを持つ決まりです。申請するときに、ブラウザで署名し直します。

</details>

---

前: [9-5 決めたことを残す](05-docs.md) ／ 次: [第 10 部 10-1 AAB と Play App Signing](../10-play/01-app-bundle.md)
