# SES

[目次](../README.md) ＞ [技術カード](README.md) ＞ SES

## 一言で

AWS のメールのサービスです（Simple Email Service）。アプリから、確認済みのドメインやアドレスを送り主にしてメールを送れます。自分のドメイン宛てのメールを **受けて**、S3 に置いたり Lambda を呼んだりもできます。

## 仕組み

```mermaid
flowchart LR
    A["アプリ（Lambda）"] -->|"SendEmail"| S["SES"]
    S --> M["受け取る人のメールサーバー"]
    D["送り主のドメイン<br/>（DNS で確認・DKIM）"] -. "なりすましでない証明" .-> S
```

- **送り主の確認**: 送り主にするドメイン（またはアドレス）が自分のものだと、DNS の設定（DKIM など）で示す。確認していない送り主からは送れない
- **サンドボックス**: 最初は、確認済みのアドレスにしか送れず、送る量にも上限がある。本番で使うには、AWS に申し出て解除してもらう
- **料金**: 送った通数と、受けた通数（どちらも 1,000 通で 0.1 USD ほど）
- **受信**: ドメインの MX を SES の受信（`inbound-smtp.<リージョン>.amazonaws.com`）に向け、**受信のルール** で宛先ごとに動作（S3 に置く・Lambda を呼ぶ・SNS に送る・はね返す）を決める。ルールのまとまり（ルールセット）は、アカウントとリージョンで 1 つだけ有効
- **設定セット**: 送ったメールの到達・はね返り（バウンス）・苦情の記録など


### 本物のメールと認めてもらう 3 つの印

| 印 | 何を示すか | DNS に書くもの |
|---|---|---|
| SPF | このドメインのメールを出してよい送信元 | `TXT`: `v=spf1 include:amazonses.com -all` |
| DKIM | 途中で書き換えられていないこと（署名） | SES が示す `CNAME` を 3 つ |
| DMARC | SPF・DKIM に合わないメールの扱いの方針 | `_dmarc` の `TXT`: `v=DMARC1; p=none` など |

受信者は、**差出人（`From`）のドメイン** とこの 3 つが合っているかを見ます。だから、受けたメールを転送するときに差出人を元のままにすると、合わなくなります。

## 最小の使い方

送るには、ドメインの確認とサンドボックスの解除が要ります（AWS のアカウントと DNS の設定が要ります）。

```ts
import { SESv2Client, SendEmailCommand } from '@aws-sdk/client-sesv2';

const ses = new SESv2Client({});
const out = await ses.send(new SendEmailCommand({
  FromEmailAddress: 'noreply@example.com',                 // 確認済みのドメインのアドレス
  Destination: { ToAddresses: ['alice@example.com'] },
  Content: {
    Simple: {
      Subject: { Data: '【例】申請を承認しました', Charset: 'UTF-8' },
      Body: { Text: { Data: '申請を承認しました。', Charset: 'UTF-8' } },
    },
  },
}));
console.log(out.MessageId);
```

Lambda に送る許可を与えるとき（CDK）は、送り主のドメインに絞ります。

```ts
fn.addToRolePolicy(new iam.PolicyStatement({
  actions: ['ses:SendEmail'],
  resources: ['arn:aws:ses:ap-northeast-1:123456789012:identity/example.com'],
}));
```

## このリポジトリでは

| 場所 | 見どころ | 章 |
|---|---|---|
| [infra/lib/config.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/config.ts) の `notify` | `log`（記録だけ）か `ses`（送る）か。本番は送り主のドメインを確かめ、サンドボックスを出たので `ses`。ドメインのない開発用は `log` | [8-7](../08-aws/07-sqs-ses-kms.md) |
| [api/src/notify/handler.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/notify/handler.ts) の `send` | `log` のときは、件名と本文の長さだけを記録。宛先と本文は書かない | [8-7](../08-aws/07-sqs-ses-kms.md) |
| 同 `emailOf` | 送り先は持たず、送るたびに Cognito から確認済みのアドレスを引く | [8-7](../08-aws/07-sqs-ses-kms.md) |
| [infra/lib/console-app.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/console-app.ts) | `ses` のときだけ、送り主のドメインと設定セットに絞った `ses:SendEmail` を許す。設定セットが、はね返りと苦情を EventBridge に流す | [8-7](../08-aws/07-sqs-ses-kms.md) |
| [api/src/notify/feedback.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/notify/feedback.ts) の `recordFeedback` | はね返り・苦情を、送るときに付けたタグ（`publisher`・`notice`・`event`）で、宛先を見ずに操作の記録に残す | [8-7](../08-aws/07-sqs-ses-kms.md) |
| [infra/lib/mail-stack.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/mail-stack.ts) | 本番のドメインの ID（DKIM・MAIL FROM）・SPF・DMARC・MX、`contact@`・`alerts@` だけを受けるルール、S3 と転送の Lambda、SMTP の IAM ユーザー | [8-7](../08-aws/07-sqs-ses-kms.md) |
| [api/src/mail/forward.ts](https://github.com/duwenji/yorisoi-console/blob/main/api/src/mail/forward.ts) の `rewrite` | 転送するとき、差出人を受けたアドレスに変え、元の相手を `Reply-To` に入れる | [8-7](../08-aws/07-sqs-ses-kms.md) |

## よくある間違い

| 間違い | 起きること | 正しくは |
|---|---|---|
| サンドボックスのまま本番に出す | 確認していない宛先に届かない | 解除を申し出る。それまでは送らない作りに |
| 送り主のドメインの確認（DKIM など）をしない | 迷惑メールとみなされる・送れない | DNS を設定する |
| 宛先や本文をログに残す | 個人情報がログに広がる | 残すのは件名・ID など最小限 |
| 同じ知らせを何度も送る | 受け取る人が困る | 冪等に（[技術カード: SQS](sqs.md)） |
| はね返り・苦情を放っておく | 送信の評判が下がり、止められることがある | 設定セットで記録して、宛先を見直す |
| 受けたメールを、差出人のまま SES から転送する | SPF・DMARC に合わず、迷惑メールになるか届かない | 差出人を自分のアドレスに、元の相手を `Reply-To` に |
| 受信のルールセットを作っただけで終える | メールを受けない | ルールセットを有効にする（1 つだけ） |

## 版と公式ドキュメント

| 項目 | 版 |
|---|---|
| `@aws-sdk/client-sesv2` | 3.1146 以上（`api/package.json`） |

- [SES の開発者ガイド](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/Welcome.html)
- [サンドボックスからの移行](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/request-production-access.html)
- [送信元の確認（ID）](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/verify-addresses-and-domains.html)
- [メールの受信](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/receiving-email.html)
- [SMTP の認証情報](https://docs.aws.amazon.com/ja_jp/ses/latest/dg/smtp-credentials.html)
