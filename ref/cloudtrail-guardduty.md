# CloudTrail と GuardDuty

[目次](../README.md) ＞ [技術カード](README.md) ＞ CloudTrail と GuardDuty

## 一言で

**CloudTrail** は、AWS のアカウントで「だれが・いつ・何をしたか」を記録するサービスです。**GuardDuty** は、その記録や通信から、鍵の漏れや怪しい動きを自動で見つけるサービスです。あわせて、外から使える設定を見つける **IAM Access Analyzer** もここで扱います。

## 仕組み

```mermaid
flowchart LR
    U["人・Lambda・CloudFormation"] -->|"API を呼ぶ"| AWS["AWS"]
    AWS --> CT["CloudTrail<br/>（イベント履歴 90 日）"]
    CT -->|"証跡"| S3["S3（長く残す）"]
    CT --> GD["GuardDuty<br/>（怪しい動きを見つける）"]
    CT --> EB["EventBridge<br/>（決めた出来事を拾う）"]
    GD --> EB
    AA["IAM Access Analyzer<br/>（外から使える設定）"] --> EB
    EB --> SNS["SNS → メール"]
```

- **イベント履歴**: 何もしなくても、管理の操作が 90 日分見られる。長く残すには **証跡**（trail）を作り、S3 に置く。管理の操作の最初の 1 つの証跡は無料（S3 の保管料だけ）
- **全リージョン**: 証跡は全リージョンをまとめて記録できる。IAM・ルートのログインなどの **グローバル** な出来事は us-east-1 に届く
- **GuardDuty**: 有効にするだけで、CloudTrail・DNS・通信の記録を自分で読み、見つけたもの（finding）に重要度（低 1〜3・中 4〜6・高 7〜8 など）を付ける。最初の 30 日は無料で、そのあいだに見積もりが出る
- **Access Analyzer**: S3・KMS・Secrets Manager・ロールなどの権限を読み、アカウントの外から使えるものを見つける。外からのアクセスの分析は無料
- 見つけたものは **EventBridge** の出来事になるので、ルールで拾ってメールにできる

## 最小の使い方

有効にするとお金がかかるものがあります（AWS のアカウントが要ります）。

```sh
# だれがロールを作ったか（イベント履歴、無料）
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=CreateRole --max-results 5

# GuardDuty を有効にし、見本の検出を出してみる
aws guardduty create-detector --enable
aws guardduty create-sample-findings --detector-id <id> --finding-types UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS

# Access Analyzer を作り、未対応の検出を見る
aws accessanalyzer create-analyzer --analyzer-name my-account --type ACCOUNT
aws accessanalyzer list-findings-v2 --analyzer-arn <arn> --filter '{"status":{"eq":["ACTIVE"]}}'
```

GuardDuty の見つけたもののうち、重要度「中」以上だけを拾う EventBridge のルール（CDK）:

```ts
new events.Rule(this, 'GuardDutyFindings', {
  eventPattern: { source: ['aws.guardduty'], detailType: ['GuardDuty Finding'], detail: { severity: [{ numeric: ['>=', 4] }] } },
  targets: [new targets.SnsTopic(topic)],
});
```

## このリポジトリでは

| 場所 | 見どころ | 章 |
|---|---|---|
| [infra/lib/account-guard-stack.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/account-guard-stack.ts) | 東京に証跡（全リージョン・変更だけ・ファイルの検証・1 年）、GuardDuty と Access Analyzer の知らせ。us-east-1 にルートの利用と、CDK 以外の IAM の変更の知らせ | [8-11](../08-aws/11-watch-and-cost.md) |
| [docs/operations/deploy.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/operations/deploy.md)「アカウントの守り」 | GuardDuty・Access Analyzer・S3 の公開の防止は CLI で有効にする。SSO のロールの検出は、意図したものとして規則で閉じる | [8-11](../08-aws/11-watch-and-cost.md) |

## よくある間違い

| 間違い | 起きること | 正しくは |
|---|---|---|
| IAM の変更を拾うルールを東京に置く | 何も届かない | グローバルな出来事は us-east-1 で拾う |
| 配備でのロールの変更まで知らせる | 毎回メールが届き、大事な知らせが埋もれる | CDK の実行ロール（`cdk-…`）を通した変更は除く |
| GuardDuty の見本に、重要度「低」のものを選ぶ | 「中」以上のルールで拾われず、知らせが届かないように見える | 重要度「高」の見本で試す |
| Access Analyzer の検出を全部「危ない」と読む | SSO のロールなど、意図した外からの利用まで直そうとする | 中身を見て、意図したものは規則で閉じる |
| 見張りを全部入れる | 費用と知らせが増え、読まなくなる | 読み切れる量にとどめる |

## 版と公式ドキュメント

| 項目 | 版 |
|---|---|
| `aws-cdk-lib`（`aws-cloudtrail`・`aws-events`） | 2.272 以上（`infra/package.json`） |

- [CloudTrail のユーザーガイド](https://docs.aws.amazon.com/ja_jp/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [GuardDuty のユーザーガイド](https://docs.aws.amazon.com/ja_jp/guardduty/latest/ug/what-is-guardduty.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/what-is-access-analyzer.html)
