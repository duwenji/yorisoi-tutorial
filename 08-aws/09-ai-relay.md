# 8-9 運営の AI の中継

[目次](../README.md) ＞ 第 8 部 ＞ 8-9

> Bedrock の仕組みと最小の使い方は [技術カード: Amazon Bedrock](../ref/bedrock.md)、設定の置き場所は [技術カード: Parameter Store](../ref/parameter-store.md) にあります。

## この章で学ぶこと

- 端末に AI のキーを置かずに、運営の負担で AI を使わせる「中継」の形
- 本物のアプリだけに使わせる仕組み（使い捨ての値・Play Integrity・トークン）
- 1 日の回数と 1 か月の費用を、DynamoDB の条件つきの更新で守る方法
- たっぷりプラン: Google Play の購入を中継が確かめて、上限を広げる
- 使われ方を、だれのものか分からない形で日ごとに残す
- 設定を配備し直さずに変える（Parameter Store）
- Amazon Bedrock の Converse API で、モデルを差し替えられるように呼ぶ
- 「残さないもの」をテストで守る
- 管理システムとは別のスタックにする理由

## 何を作ったのか

[4-3](../04-outside/03-ai.md) で見たように、散策ガイドには AI を呼ぶ経路が 2 つあります。散策者のキーで AI サービスを直接呼ぶ「自分のキー」と、運営のサーバーを通す「運営の AI」です。この章は、後者のサーバーの側、**中継**（relay）を読みます。

決めたことは platform の [API-AI-RELAY](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-AI-RELAY.md)、やりとりの形は [API-AI-RELAY](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-AI-RELAY.md) にあります。コードは yorisoi-console の [api/src/relay/](https://github.com/duwenji/yorisoi-console/tree/main/api/src/relay) と [infra/lib/relay-stack.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/relay-stack.ts) です。

```mermaid
flowchart LR
    APP["アプリ<br/>（kit-llm の RelayClient）"] -->|"HTTPS"| WAF["AWS WAF<br/>（本番だけ。スタジオ・管理システムと共用）"]
    WAF --> API["API Gateway<br/>（REST API）"]
    API --> FN["Lambda<br/>relay/handler.ts"]
    FN --> DB[("DynamoDB<br/>使い捨ての値・トークン・回数・月の費用")]
    FN --> PS["Parameter Store<br/>1 日の上限・月の予算・モデル"]
    FN --> BR["Amazon Bedrock<br/>（東京で処理するモデル）"]
    FN -. "本物のアプリかを聞く" .-> PI["Google<br/>Play Integrity"]
    FN -. "購入を確かめる" .-> PB["Google Play<br/>Developer API"]
    U["Lambda<br/>relay/usage-handler.ts<br/>（毎日 0 時 30 分）"] --> DB
    FN --> CW["CloudWatch<br/>数だけのログと警報"]
```

中継がすることは、言ってしまえば **プロンプトを受け取って Bedrock に渡し、返事を返す** だけです。難しいのは、その手前の守りです。キーのいらない AI の入口は、放っておけば世界中から使い放題になります。守るものは 3 つです。

| 守るもの | どう守るか | 決定 |
|---|---|---|
| だれが使えるか | Play から入れた本物のアプリだけ | R-7 |
| どれだけ使えるか | 1 台 1 日 30 回、たっぷりプランは 1 つの購入につき 1 日 200 回（どちらも運営が 5〜300 で変えられる。準備役と手がかり作りはその 2 割まで）、1 か月の予算 | R-2・R-10・R-14・R-16 |
| 何を残すか | プロンプトと返事は保存しない。数だけを残す | R-13 |

## 管理システムとは別のスタックにする

中継は、管理システムと同じ AWS アカウントに置きますが、**別のスタック**、それも別の CDK のアプリです（[infra/bin/relay.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/bin/relay.ts)）。

```ts
// The relay is its own CDK app, so it deploys without the console's builds and keys:
// npx cdk -a "npx tsx bin/relay.ts" deploy -c env=dev
const stack = new RelayStack(app, `YorisoiAiRelay-${name}`, { /* … */ });
```

- 管理システムが止まっても、散策中の AI は止まらない。逆も同じ（R-6）
- 管理システムの画面のビルドや鍵がなくても、中継だけを配備できる
- 配備の失敗や巻き戻しが、もう一方を巻き込まない

API は、管理システム（[8-3](03-lambda-apigw.md)）の **HTTP API** ではなく **REST API** にしています。安くて速いのは HTTP API ですが、AWS WAF（送信元ごとの要求の数を制限する防火壁）を付けられるのは REST API だけだからです。キーのいらない入口なので、送信元ごとの制限を付けられることを優先しました。WAF は月に数ドルかかるので、本番だけに付けます。

本番の WAF の **ウェブ ACL**（ルールをまとめたもの）は 1 つだけで、中継のスタックが作ります（[infra/lib/waf.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/waf.ts) の `sharedWebAcl`）。ウェブ ACL は 1 つにつき月 5 USD かかるので、スタジオの API（[8-12](12-studio.md)）と管理システムのユーザープール（[8-4](04-cognito.md)）も、同じものにつなぎます（console [ARCH-001](https://github.com/duwenji/yorisoi-console/blob/main/docs/design/architecture.md) A-28）。

```ts
...hosts.map((h, i) => ({
  name: `RateLimit${h.rule}`,
  // …
  statement: { rateBasedStatement: { limit: LIMIT, evaluationWindowSec: 300, aggregateKeyType: 'IP', scopeDownStatement: hostIs(h.host) } },
})),
```

- 送信元ごとの回数（5 分 300 回）は、要求の **宛先** で分けて数える。`relay.yorisoi-guide.com` あて、`local.yorisoi-guide.com` あて、それ以外（ユーザープールなど）で別々に数えるので、1 つの用途の使い方がほかの用途の回数を減らさない
- ウェブ ACL の ARN は Parameter Store（`/yorisoi-ai-relay/<env>/waf-acl-arn`）に置き、スタジオと管理システムは配備のときに読んでつなぐ（`attachSharedWebAcl`）。だから **中継を先に配備する**

## 判断と、読み書きを分ける

[relay.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/relay.ts) の関数は、AWS の SDK を直接は作りません。外の世界は `RelayPorts` という形で受け取ります。

```ts
export interface RelayPorts {
  db: DynamoDBDocumentClient;
  table: string;
  now: () => Date;
  random: (bytes: number) => string;
  installKey: string;
  packages: string[];
  settings: () => Promise<Settings>;
  verifyIntegrity?: (token: string, expect: { packageName: string; requestHash: string; now: Date }) => Promise<string | undefined>;
  generate: (model: ModelChoice, system: string, user: string, maxTokens: number) => Promise<ModelReply>;
  converse: (model: ModelChoice, call: AgentCall, maxTokens: number) => Promise<AgentReply>;
  tools: Record<number, ToolDefinition[]>;
  metric: (name: string, value: number) => void;
  purchases?: {
    check: (packageName: string, purchaseToken: string) => Promise<PurchaseCheck | undefined>;
    acknowledge: (packageName: string, productId: string, purchaseToken: string) => Promise<void>;
  };
  plusProducts: string[];
  // …
}
```

本物は [aws.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/aws.ts) の `awsPorts` が作り、テストは代役を渡します。時計（`now`）・乱数（`random`）・AI（`generate`・準備役の `converse`）・Google Play の購入の確かめ（`purchases`）まで外から受け取るので、テストでは「日本時間の 0 時をまたぐ」「AI が失敗する」「月の予算を超える」を一瞬で作れます。[2-3](../02-compose/03-manual-di.md) の `ChannelSync`、[8-8](08-kotlin-lambda.md) の機械審査と同じ作りです。

`verifyIntegrity` が `?`（なくてもよい）なのは、開発用の中継では Play Integrity を確かめないからです（下で見ます）。

## 本物のアプリだけに: セッション

アプリは、AI を呼ぶ前にセッションを開きます。手順は 2 回の往復です。

```mermaid
sequenceDiagram
    participant App as アプリ
    participant Relay as 中継
    participant G as Google（Play Integrity）
    App->>Relay: POST /v1/session/challenge
    Relay-->>App: nonce（5 分）
    App->>App: 判定を取る（requestHash = SHA-256(installId.nonce)）
    App->>Relay: POST /v1/session（installId・nonce・判定・アプリの版）
    Relay->>Relay: nonce を消す（1 回だけ・5 分以内）
    Relay->>G: 判定を読み解いてもらう
    G-->>Relay: アプリ・端末の判定
    Relay-->>App: トークン（24 時間）と今日の残りの回数
```

### 使い捨ての値（nonce）

`challenge` は、乱数の値を 5 分の期限つきで DynamoDB に置きます。`session` は、その値を **条件つきで消します**。

```ts
await ports.db.send(
  new DeleteCommand({
    TableName: ports.table,
    Key: { PK: `NONCE#${nonce}`, SK: 'NONCE' },
    ConditionExpression: 'attribute_exists(PK) AND expiresAt > :now',
    ExpressionAttributeValues: { ':now': now.toISOString() },
  }),
);
```

「あって、期限内なら消す」を 1 回の操作で行うので、同じ値で 2 回セッションを開こうとしても、2 回目は条件に外れて失敗します（`nonce_invalid`）。[8-5](05-dynamodb.md) の条件つき書き込みの使い方です。期限の切れた値は、TTL で DynamoDB が自動で消します。

### Play Integrity

アプリは、Google Play の **Play Integrity API** から「Play から入れた本物のアプリが、まともな端末で動いている」という判定を受け取り、中継に送ります。判定には、アプリが決めた `requestHash`（`installId` と `nonce` を SHA-256 にかけたもの）が入るので、別のセッションの判定を使い回せません。

中継は判定を Google に読み解いてもらい、[integrity.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/integrity.ts) の `checkVerdict` で中身を確かめます。

```ts
if (request?.requestPackageName !== expect.packageName) return 'package';
if (request.requestHash !== expect.requestHash) return 'request_hash';
// … 5 分より古い判定は使わない …
if (payload.appIntegrity.appRecognitionVerdict !== 'PLAY_RECOGNIZED') return 'app';
if (!payload.deviceIntegrity?.deviceRecognitionVerdict?.includes('MEETS_DEVICE_INTEGRITY')) return 'device';
return undefined;
```

Google に読み解いてもらうには、運営の Google Cloud のサービスアカウントでログインします。その鍵は Secrets Manager に、手で入れて置きます（CDK のコードには書かない）。Play Integrity とサービスアカウントは、Google Play の側の準備が要るので、詳しくは第 10 部で扱います。

開発用の中継には、この確かめがありません（`verifyIntegrity` がない）。開発中のアプリは Play から入れたものではないので、判定が通らないからです。代わりに、開発用は月の予算を小さくしています（[relay-config.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/relay-config.ts)）。

### installId とトークン

```ts
const install = createHmac('sha256', ports.installKey).update(installId, 'utf8').digest('base64url');
// … 1 台 1 日 5 回まで（SESSIONS#…）…
const token = ports.random(32);
await ports.db.send(
  new PutCommand({ TableName: ports.table, Item: { PK: `TOKEN#${sha256(token)}`, SK: 'TOKEN', install, /* … */ } }),
);
```

- `installId` はそのまま残さず、中継だけが知る鍵（`installKey`）で **HMAC** にしてから使います。テーブルを見られても、どの端末の記録かは分かりません
- トークンも、そのものではなく **SHA-256 のハッシュ** を鍵にして置きます。テーブルが漏れても、そこからトークンを作り直せません（パスワードを平文で置かないのと同じ考え方）
- セッションは 1 台 1 日 5 回まで。トークンを何度も取り直して回数の数え方をすり抜けることを防ぎます

## 回数を守る: 先に 1 つ取る

AI を呼ぶ処理（解説・話しかけの `generate`、準備役の `agent`）は、どれも AI を呼ぶ **前に**、今日の回数を 1 つ取ります（`takeOne`）。

```ts
/** Takes one of today's calls before calling, so parallel calls can't pass the limit. */
async function takeOne(ports: RelayPorts, caller: Caller, key: { PK: string; SK: string }, dailyLimit: number, keepUntil: number): Promise<number> {
  try {
    const out = await ports.db.send(
      new UpdateCommand({
        TableName: ports.table,
        Key: key,
        UpdateExpression: 'ADD #n :one SET #ttl = :ttl',
        ConditionExpression: 'attribute_not_exists(#n) OR #n < :limit',
        ExpressionAttributeNames: { '#n': 'count', '#ttl': 'ttl' },
        ExpressionAttributeValues: { ':one': 1, ':limit': dailyLimit, ':ttl': keepUntil },
        ReturnValues: 'UPDATED_NEW',
      }),
    );
    return Number(out.Attributes?.count ?? 1);
  } catch (e) {
    if (isConditionFailure(e)) throw new RelayError('daily_limit_reached', 'Today’s calls are used up', await quotaOf(ports, caller, dailyLimit));
    throw e;
  }
}
```

もし「今の回数を読む → 上限より少なければ AI を呼ぶ → 回数を足す」と 3 回に分けて書くと、同じ端末から 2 つの要求が同時に来たとき、どちらも「まだ 29 回」と読んで、31 回目まで通ってしまいます。**読んで確かめて足す、を 1 回の条件つき更新で行う** ので、同時に来ても上限を超えません。

回数の鍵（`quotaKey(caller.counter, now)`）は `QUOTA#<数える相手>` と `DAY#<日本の日付>` です。数える相手は、無料なら端末（installId の HMAC）、たっぷりプランなら購入（`P-` と購入トークンのハッシュ）です。日付が鍵に入っているので、日本時間の 0 時を過ぎれば新しい日の記録になり、数え直しの処理は要りません。古い記録は TTL で 7 日後に消えます。

先に取った回数は、AI のサービスが失敗したら返します（`ADD #n :minus`）。散策者のせいでない失敗で、回数を減らさないためです。一方、AI が答えを断った（`model_refused`）・途中で切れた（`incomplete_output`）ときは、AI を呼んだ費用がかかっているので、返しません。

## 費用を守る: 月の予算

1 台ずつの上限があっても、使う人が増えれば費用は増えます。そこで、中継全体の 1 か月の予算も持っています（R-10）。

```ts
const microUsd = Math.ceil(reply.inputTokens * model.price.inputPerMTok + reply.outputTokens * model.price.outputPerMTok);
await ports.db.send(
  new UpdateCommand({ TableName: ports.table, Key: spendKey, UpdateExpression: 'ADD microUsd :c', /* … */ }),
);
```

- 単価は「100 万トークンあたり何ドル」なので、トークンの数に掛けると、ちょうど **100 万分の 1 ドル**（マイクロドル）の単位になります。小数を足し上げると誤差がたまるので、整数で足しています
- 呼ぶ前に今月の合計を読み、予算に達していれば `relay_paused` で止めます。アプリは定型文で続け、「設定で自分のキーに切り替えられます」と知らせます
- 予算の 80% と、止まったときに、運営にメールが届きます（CloudWatch の警報 → SNS）

AWS には予算を見張る **AWS Budgets** もありますが、請求の反映が数時間〜1 日遅れます。その間に使われすぎるので、止める判断には使わず、中継が自分で足し上げています。

## たっぷりプラン: 購入を中継が確かめる

アプリは無料で、1 日 30 回を超えて使いたい人は、アプリの中で **たっぷりプラン**（定期購入）を買えます（R-15〜R-23）。上限は 1 日 200 回です。

アプリが「買いました」と言うだけで上限を広げると、改造したアプリがいくらでも使えてしまいます。そこで、アプリは Google Play の課金ライブラリで買ったあと、**購入トークン** を中継の `POST /v1/plan` に送り、中継が Google に確かめます（[relay.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/relay.ts) の `plan`）。

```ts
const check = await ports.purchases.check(caller.packageName, purchaseToken);
if (!check || !check.productIds.includes(productId)) throw new RelayError('invalid_request', 'The purchase is not this app’s plan');
const now = ports.now();
if (!check.active || !check.expiresAt || (check.test && !ports.acceptTestPurchases)) {
  ports.metric('PlanNotActive', 1);
  throw new RelayError('plan_not_active', 'The plan is not active');
}
if (!check.acknowledged) await ports.purchases.acknowledge(caller.packageName, productId, purchaseToken);
```

- **Google に聞く**: `purchases.check` は Google Play Developer API（`purchases.subscriptionsv2.get`）を呼びます（[play-billing.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/play-billing.ts) の `readPurchase` が返事を読む）。パッケージ名がセッションのアプリと同じか、商品がたっぷりプランか、有効か、いつまでかを確かめます
- **承認する**: Play は、3 日以内に承認（acknowledge）されない購入を返金します。中継が確かめてから承認するので、中継が認めた購入だけが残ります
- **数える単位は購入ごと**: 確かめた購入は、購入トークンの **ハッシュ** だけを残し（R-13）、回数を `QUOTA#P-<ハッシュ>` で数えます。同じ購入を何台にも入れても、上限は台数倍になりません（R-16）
- **更新の切れ目**: 定期購入の更新を Google が処理している間は、期限が少し過ぎても、たっぷりプランのまま続けます（`RENEWAL_MINUTES`）

Google に聞くための鍵（サービスアカウント）は、Play Integrity と同じく Secrets Manager に手で入れます。サービスアカウントの仕組みは第 10 部で扱います。

## 確かめる AI の回数は数えない

話し手が作った解説は、もう 1 つの AI（**確かめる AI**、`kind` が `review`）が事実と言い切りを確かめ、必要なら作り直させます（platform [TALK-QUALITY](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/talk-quality.md) C-9）。確かめと作り直しは、散策者が頼んだものではないので、1 日の回数に数えません。

ただ、「数えない」呼び出しを無制限にすると、回数の守りに穴が開きます。そこで、解説を作ったときに中継が `reviewId` を返し、それを付けた呼び出しだけを、1 つの解説につき **2n + 1 回**（n は作り直しの最大の回数。確かめが n + 1 回、作り直しが n 回）まで数えません（C-10）。`REVIEW#<ハッシュ>` の項目の残り（`left`）を、条件つきで 1 つずつ減らして数えます（`takeUncounted`）。回数と同じ「読んで確かめて減らす、を 1 回で」の形です。

## 使われ方を日ごとに残す

1 日の上限は、何回にすればよいでしょう。決めるには、散策者がふだん何回使っているかを知る必要があります。でも中継は、プロンプトも、だれが使ったかも残さない約束です（R-13）。

そこで、毎日 0 時 30 分（日本時間）に別の Lambda（[usage-handler.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/usage-handler.ts)）が、前の日の回数の項目（`QUOTA#…`・`DAY#<前の日>`）を全部読み、**分布だけ** を残します（[usage.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/usage.ts) の `recordDailyUsage`）。

| 残すもの | 意味 |
|---|---|
| `installs`・`calls` | 使った端末の数と、呼び出しの合計 |
| `median`・`p90`・`max` | 1 台あたりの回数の真ん中・90% の値・いちばん多い値 |
| `limit`・`atLimit` | その日の上限と、上限まで使った端末の数 |
| `plus` | たっぷりプランの購入について、同じもの |

どの端末が何回使ったかは残しません。回数の項目そのものは 7 日で消えますが、分布は 400 日残します（`USAGE_DAYS`）。去年の同じ季節と比べられるようにするためです。無料の上限の 30 回も、この分布（開発用の中継で、1 日の 90% の値が 29 回）から決めました。

## 設定を配備し直さずに変える: Parameter Store

1 日の上限（無料とたっぷりプランの 2 つ）・月の予算・使うモデル（話し手・準備役・手がかり作り・確かめる AI の 4 つ）・作り直しの最大の回数は、コードではなく **Parameter Store**（AWS Systems Manager）に置いています（R-14）。

```ts
settings: async () => {
  if (settings && settings.until > Date.now()) return settings.value;
  const out = await ssm.send(new GetParametersCommand({ Names: [limitParam, plusLimitParam, budgetParam, modelParam, agentModelParam, hintsModelParam, reviewModelParam, reviewRoundsParam] }));
  // …
  const read = readSettings({ dailyLimit: value(limitParam), plusLimit: value(plusLimitParam), /* … */ }, defaults, emitMetric);
  settings = { value: read, until: Date.now() + SETTINGS_SECONDS * 1000 };
  return read;
},
```

- 運営は、AWS のコンソールで値を書き換えるだけで変えられます。配備し直す必要はありません
- 中継は読んだ値を 5 分覚えておきます（`SETTINGS_SECONDS`）。呼び出しのたびに読むと遅く、費用もかかるからです。だから、書き換えてから効くまでに最大 5 分かかります
- 値がおかしい（上限が 5〜100 の整数でない、一覧にないモデル）ときは、止まらずに既定の値で動き、`InvalidSetting` の数を出して警報で知らせます（`readSettings`）。設定の打ち間違いで、散策者の AI が全部止まるのは避けたいからです

CDK は、これらのパラメータを最初の値で作ります。CloudFormation は、CDK のコードの値が変わったときにしかパラメータを書き換えないので、運営が手で変えた値は、ほかの理由で配備し直しても戻りません（[relay-stack.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/relay-stack.ts) のコメント）。

## Bedrock を呼ぶ

AI は **Amazon Bedrock** で呼びます。AWS の中で、いくつもの会社のモデルを同じやり方で呼べるサービスです。

```ts
const out = await bedrock.send(
  new ConverseCommand({
    modelId: model.profile,
    system: [{ text: system }],
    messages: [{ role: 'user', content: [{ text: user }] }],
    inferenceConfig: { maxTokens },
  }),
);
```

- **Converse API** は、モデルによらず同じ形で呼べます。だから運営は、Parameter Store の値を変えるだけで、DeepSeek V3.2 と Claude Haiku 4.5 を切り替えられます（R-5）
- **キーを持ちません**。Lambda の IAM ロールに「一覧のモデルだけを呼んでよい」という許可を付けています。漏れて困るキーが、そもそもありません（[8-1](01-aws-basics.md) の最小の権限）
- 呼ぶのは、日本の中で処理されるモデル（東京で動くモデルか、東京・大阪で処理する `jp.` の推論プロファイル）だけです
- 出力の上限（`MAX_OUTPUT_TOKENS`）と入力の長さの上限を中継が決めます。散策の語りより長い使い方をしても得にならないようにするためです（R-9）

### 用途ごとのモデルと、道具つきの呼び出し

アプリは、呼び出しごとに **用途**（`purpose`）を送ります。解説・雑談（`guide`・`chat`）のほかに、準備役（`agent`）と手がかり作り（`hints`）があります（[4-6](../04-outside/06-agent.md)、platform AGENT A-16・A-45）。中継は用途ごとにモデルを選びます。

| 用途 | 既定のモデル | 道具 | 出力の上限 |
|---|---|---|---|
| `guide`・`chat`（話し手） | Qwen3 235B A22B 2507 | なし | 1,024 トークン |
| `agent`（準備役） | Qwen3 235B A22B 2507 | あり | 2,048 トークン |
| `hints`（手がかり作り） | Kimi K2.5 | なし | 1,024 トークン |

用途ごとにモデルを分けたのは、得意なことが違ったからです。試しでは、準備役は Qwen3 が速く安く、手がかり作りは Kimi K2.5 が不向きな手がかりを作りにくいものでした。話し手は、DeepSeek V3.2 が事実にやや忠実でしたが、答えが数秒〜1 分とばらつき、中継の時間切れ（28 秒）を超えることがありました。そこで話し手も Qwen3 にしています。遅れて答えが来ないより、少し事実の扱いが落ちても、すぐ話せるほうを選んだ形です（言い切りは「確かめる AI」で直します）。確かめる AI（`review`）も Qwen3 です。近づいてから作る解説を 1 回だけ確かめる試しでは、Claude Haiku 4.5 と同じだけ言い切りを減らし、費用は約 4 分の 1 でした。

準備役の呼び出しには、Converse の `toolConfig` で道具を渡します（[api/src/relay/aws.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/aws.ts) の `agentRequest`）。

```ts
export function agentRequest(model: ModelChoice, call: AgentCall, maxTokens: number) {
  const tools: Tool[] = call.tools.map((d) => ({ toolSpec: { name: d.name, description: d.description, inputSchema: { json: d.inputSchema as never } } }));
  let toolChoice: ToolChoice | undefined;
  if (call.mustUse) {
    toolChoice = call.tools.length === 1 && model.profile.includes('anthropic') ? { tool: { name: call.tools[0]!.name } } : { any: {} };
  }
  // … 往復の会話を Converse の messages（toolUse・toolResult）に直す
}
```

`call.tools` の定義は、アプリから受け取ったものではありません。中継が platform の `agent-tools.v1.json` の写し（`@yorisoi-console/protocol/agent-tools`）を持ち、アプリからは版と道具の名前だけを受けて、写しから引きます。知らない版や、版にない道具の名前は拒みます。アプリの側で定義を書き換えて、運営の AI を別のことに使わせないためです。写しが元と同じかは、console のテストで比べています。

モデルの答えの終わり方（`stopReason`）は、「最後まで書いた」「断った（`content_filtered` など）」「長さの上限で切れた（`max_tokens`）」の 3 つにまとめ、アプリには `model_refused`・`incomplete_output` として返します。

## 残さないもの

中継は、散策者がどこで何を聞いたかを知りうる場所です。だから「残さないもの」を決めています（R-13）。

- プロンプトと返事は、DynamoDB にもログにも書かない。Bedrock のモデルの呼び出しのログも有効にしない
- ログに書くのは、種類・モデル・トークンの数・かかった時間・エラーの種類だけ

```ts
// Counts and sizes only: never the prompt, the reply or the install (API-AI-RELAY R-13).
console.log(JSON.stringify({ event: 'generate', kind, uncounted, model: model.id, stop: reply.stop, inputTokens: reply.inputTokens, outputTokens: reply.outputTokens, ms: Date.now() - started }));
```

「書かない」という決まりは、うっかり 1 行足しただけで破れます。そこでテストで守っています（[relay.test.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/test/relay.test.ts)）。

```ts
it('keeps no prompt, reply or install id in the table (V-08)', async () => {
  const t = await token();
  await narrate(t, { system: 'SYSTEM-SECRET', user: 'USER-SECRET' });
  // … テーブルを全部読む …
  for (const secret of ['SYSTEM-SECRET', 'USER-SECRET', 'こんにちは', INSTALL, t]) expect(items).not.toContain(secret);
});
```

目印の文字列を送ってから、テーブルを全部読み、どこにも入っていないことを確かめます。`INSTALL`（installId そのもの）と `t`（トークンそのもの）も入っていないので、HMAC とハッシュで置いていることも同時に確かめられます。

## ハンズオン: 中継のテストを流して、回数の条件を壊す

DynamoDB Local を使うので、Docker が要ります（[7-4](../07-typescript/04-testing.md)）。AWS のアカウントは要りません。

### 1. 流す

```sh
cd ../yorisoi-console
npx vitest run api/test/relay.test.ts
```

```
 Test Files  1 passed (1)
      Tests  40 passed (40)
```

テストの名前を眺めてみてください。セッション・回数・予算・設定・判定・日本の日付・たっぷりプラン・確かめる AI の回数と、この章で見た守りが 1 つずつ並んでいます。

### 2. 上限ちょうどのテストを読む

```ts
it('stops at the limit and starts again after midnight in Japan (V-03, V-04)', async () => {
  const t = await token();
  for (let i = 0; i < 3; i++) expect((await narrate(t)).status).toBe(200);
  const over = await narrate(t);
  expect(over.status).toBe(429);
  expect(over.body).toMatchObject({ code: 'daily_limit_reached', quota: { limit: 3, remaining: 0, resetsAt: '2026-10-19T15:00:00.000Z' } });
  expect(calls).toHaveLength(3);

  now = new Date('2026-10-19T15:00:00.000Z');
  expect((await narrate(t)).body.quota.remaining).toBe(2);
});
```

- 上限 3 回の設定で、3 回は通り、4 回目は `429`（`daily_limit_reached`）。AI は 3 回しか呼ばれていない（`calls`）
- 時計を日本時間の 0 時（UTC の 15 時）に進めると、また使える

### 3. 条件を 1 文字変える

[relay.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/relay/relay.ts) の `takeOne` の中の、

```ts
ConditionExpression: 'attribute_not_exists(#n) OR #n < :limit',
```

の `<` を `<=` に変えて、もう一度流します。

```
 FAIL  api/test/relay.test.ts > generating > stops at the limit and starts again after midnight in Japan (V-03, V-04)
AssertionError: expected 200 to be 429 // Object.is equality
      Tests  1 failed | 39 passed (40)
```

4 回目まで通ってしまいました。費用に直結する「1 回多い」を、テストが見つけています。

### 4. 元に戻す

```sh
git checkout -- api/src/relay/relay.ts
git status
```

## つまずきやすいところ

- **「読んで、確かめて、書く」を分けない**: 同時に来た要求で上限を超えます。条件つきの更新 1 回にまとめます
- **失敗の回数の扱いを決めておく**: サービスの失敗は返し、AI を呼んで費用がかかったものは返さない
- **設定の打ち間違いで止めない**: おかしな値は既定の値で動かし、警報で知らせる
- **キーを持たない**: AWS の中のサービスは IAM ロールで呼べます。持たないキーは漏れません
- **「残さない」はテストで守る**: ログの 1 行で破れる決まりは、目印の文字列で確かめます
- **開発用と本番の違いを把握する**: 開発用は Play Integrity を確かめず、WAF もありません。本番に出す前に、本番の設定で確かめます
- **WAF の説明文に使える文字は限られる**: かっこやアポストロフィを入れると、本番の配備のときに作成が失敗します。テストで確かめておきます

## 確認問題

<details>
<summary>問 1. AI を呼ぶ前に回数を 1 つ取り、失敗したら返すのはなぜですか。呼んだあとに足すのではいけませんか。</summary>

呼んだあとに足す形では、同じ端末から同時に来た要求が、どちらも「まだ上限に達していない」と読んで、両方とも AI を呼んでしまうからです。先に条件つきの更新で 1 つ取れば、上限を超える要求は AI を呼ぶ前に止まります。失敗したときに返すのは、散策者のせいでないサービスの失敗で回数を減らさないためです。

</details>

<details>
<summary>問 2. 1 か月の予算を、AWS Budgets ではなく中継が自分で足し上げているのはなぜですか。</summary>

AWS Budgets は請求の反映が数時間〜1 日遅れるので、止める判断に使うと、その間に予算を超えて使われてしまうからです。中継は呼び出しのたびにトークン数と単価から費用を足し上げるので、予算に達したその場で止められます。

</details>

<details>
<summary>問 3. installId やトークンを、そのまま DynamoDB に置かないのはなぜですか。</summary>

テーブルが見られたり漏れたりしても、困らないようにするためです。installId は中継だけが知る鍵で HMAC にするので、どの端末の記録かが分かりません。トークンは SHA-256 のハッシュを置くので、テーブルからトークンを作り直して使うことができません。

</details>

<details>
<summary>問 4. 中継の API を、管理システムと同じ HTTP API にしなかったのはなぜですか。</summary>

キーのいらない入口なので、送信元ごとの要求の数を AWS WAF で制限したかったからです。WAF を付けられるのは REST API で、HTTP API には付けられません。

</details>

---

前: [8-8 Kotlin の Lambda](08-kotlin-lambda.md) ／ 次: [8-10 スポットのタイル配信](10-spot-tiles.md)
