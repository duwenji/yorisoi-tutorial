# Route 53

[目次](../README.md) ＞ [技術カード](README.md) ＞ Route 53

## 一言で

AWS の DNS のサービスです。ドメインを買って（登録して）、そのドメインの名前をどこに向けるか（Web は CloudFront へ、メールは SES へ、など）を書いておけます。

## 仕組み

```mermaid
flowchart LR
    R["ドメインの登録<br/>（yorisoi-guide.com を 1 年借りる）"] -->|"ネームサーバーを指す"| Z["ホストゾーン<br/>（このドメインの DNS の表）"]
    Z --> MX["MX: メールは SES の受信へ"]
    Z --> TXT["TXT: SPF・DMARC"]
    Z --> CN["CNAME: DKIM の鍵"]
    Z --> A["A（エイリアス）: CloudFront へ"]
```

- **登録**（Route 53 Domains）: ドメインを年ごとに借りる。`.com` は年 16 USD ほど。自動更新を切らすと、ほかの人に取られることがある
- **ホストゾーン**: そのドメインの DNS の表。登録すると自動で 1 つ作られ、ネームサーバー 4 つがそこを指す。1 つ月 0.5 USD
- **レコード**: 表の 1 行。`A`（住所）・`CNAME`（別名）・`MX`（メールの受け先）・`TXT`（文字。SPF・DMARC・確認用）など
- **エイリアス**: Route 53 だけの `A` レコードの形。CloudFront・API Gateway などの名前を、IP を知らずに指せる
- **連絡先と WHOIS**: 登録者の名前・住所・電話・メールは必須。既定で WHOIS には出さない（プライバシー保護）。登録者のメールに届く確認のリンクを 15 日以内に開かないと、ドメインが止まる

## 最小の使い方

ドメインの登録にはお金がかかります（AWS のアカウントが要ります）。ここでは、もうあるホストゾーンにレコードを書く CDK の例です。

```ts
import * as route53 from 'aws-cdk-lib/aws-route53';

const zone = route53.HostedZone.fromHostedZoneAttributes(this, 'Zone', { hostedZoneId: 'Z0123456789', zoneName: 'example.com' });
new route53.MxRecord(this, 'Mx', { zone, values: [{ priority: 10, hostName: 'inbound-smtp.ap-northeast-1.amazonaws.com' }] });
new route53.TxtRecord(this, 'Dmarc', { zone, recordName: '_dmarc', values: ['v=DMARC1; p=none'] });
```

書いたものは、外の DNS から引けるか確かめます。

```sh
nslookup -type=MX example.com 8.8.8.8
```

## このリポジトリでは

| 場所 | 見どころ | 章 |
|---|---|---|
| 本番のドメイン `yorisoi-guide.com` | 本番を置くアカウントの Route 53 で登録。アプリに組み込む URL はすべてこのドメインにする（作り直しで URL が変わらないように、platform ADR-PRODUCTION P-3） | [8-7](../08-aws/07-sqs-ses-kms.md) |
| [infra/lib/mail-stack.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/mail-stack.ts) | MX・SPF・DMARC と、SES が書く DKIM・MAIL FROM のレコード。ホストゾーンは ID で指す（`fromHostedZoneAttributes`） | [8-7](../08-aws/07-sqs-ses-kms.md) |

## よくある間違い

| 間違い | 起きること | 正しくは |
|---|---|---|
| 登録者のメールの確認リンクを開かない | 15 日でドメインが止まる | 登録したら受信箱を見る |
| 自動更新を切る | 期限でドメインを失う。取り戻すのに追加の費用 | 自動更新を有効に |
| 登録の直後に、そのドメインにメールを送る | 送り手の DNS が「ない」という答えを覚えていて、しばらく届かない | 15 分ほど待つ。急ぐなら別の経路で確かめる |
| 連絡先の都道府県を `Tokyo` と書く | 登録が断られる | ISO 3166-2 のコード（東京は `JP-13`） |
| ホストゾーンを `fromLookup` で探す | 合成のたびに AWS に問い合わせ、`cdk.context.json` が要る | ID が決まっているなら `fromHostedZoneAttributes` |

## 版と公式ドキュメント

| 項目 | 版 |
|---|---|
| `aws-cdk-lib`（`aws-route53`） | 2.272 以上（`infra/package.json`） |

- [Route 53 の開発者ガイド](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/Welcome.html)
- [ドメインの登録](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/registrar.html)
- [レコードの種類](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/ResourceRecordTypes.html)
