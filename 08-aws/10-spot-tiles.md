# 8-10 スポットのタイル配信

[目次](../README.md) ＞ 第 8 部 ＞ 8-10

> コンテナを動かす仕組みは [技術カード: ECS と Fargate](../ref/ecs-fargate.md)、網の仕組みは [技術カード: VPC](../ref/vpc.md)、時刻と出来事で動かす仕組みは [技術カード: EventBridge](../ref/eventbridge.md) にあります。

## この章で学ぶこと

- 公開のサーバーに毎回問い合わせる代わりに、運営が前もって作ったタイルを配る形
- Lambda では収まらない長いバッチを、**ECS の Fargate** でコンテナとして動かす
- **VPC** を公開サブネットだけにして、NAT ゲートウェイの費用を払わない
- **EventBridge Scheduler** で毎週動かし、**EventBridge のルール** で失敗を拾う
- 中身が変わったタイルだけを上げて、アプリの取り直しを安くする
- 壊れたデータで差し替えない守り

## 何を作ったのか

3 つのアプリ（散策ガイド・CycleGuide・TabiGuide）は、近くのスポット（史跡・公園・お店など）を OpenStreetMap（OSM）から探します。[4-1](../04-outside/01-http-json.md) で見たように、もとは公開の **Overpass** のサーバーに、散歩のたびに問い合わせていました。Overpass はだれでも使える代わりに混みやすく、取れないことがあります。散策者の位置（検索の中心）も、そのたびに第三者のサーバーに届きます。

そこで、運営が **日本全体のスポットを週に 1 回まとめて作り、地域ごとの小さなファイル（タイル）にして配る** ことにしました。決めたことは platform の [API-SPOT-TILES](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-SPOT-TILES.md)、タイルの形は [API-SPOT-TILES](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-SPOT-TILES.md) にあります。コードは yorisoi-console の [infra/lib/tiles-stack.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/lib/tiles-stack.ts) と [tiles/](https://github.com/duwenji/yorisoi-console/tree/main/tiles)、運用の手順は [docs/operations/spot-tiles.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/operations/spot-tiles.md) です。

```mermaid
flowchart LR
    GF["Geofabrik<br/>日本の OSM の抽出（約 2GB）"] -->|"毎週ダウンロード"| B
    subgraph STACK["YorisoiSpotTiles"]
        SCH["EventBridge Scheduler<br/>毎週水曜 3:00"] -->|"タスクを動かす"| B["ECS Fargate のタスク<br/>tiles/build.sh"]
        B -->|"変わったタイルだけ"| S3[("S3<br/>v1/base/・v1/shops/・v1/events/")]
        B -->|"地域の催しのまとめ"| SNS
        S3 --> CF["CloudFront"]
        B -. "エラーで止まる" .-> RULE["EventBridge のルール"] --> SNS["SNS<br/>運営にメール"]
    end
    CF -->|"geohash 5 桁のタイル"| APP["アプリ<br/>kit-geo の SpotTiles"]
```

| 決定 | 中身 |
|---|---|
| S-2 | タイルは geohash 5 桁（約 4km × 5km、[技術カード: ジオハッシュ](../ref/geohash.md)）ごとに 1 枚 |
| S-5 | 日本全体を、週に 1 回作り直す |
| S-6 | Geofabrik の抽出から作る。バッチは EventBridge Scheduler から ECS Fargate で動かす。前の週より大きく減っていれば差し替えない |
| S-7 | 管理システムとも AI の中継とも別のスタック。S3 に置き、CloudFront で配る。だれでも読める |
| S-8 | URL は版を含まない固定の形。中身が変わったタイルだけ `ETag` が変わる |
| S-12 | CloudFront のアクセスログを取らない |

アプリの側は、platform の [kit-geo の SpotTiles](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/SpotTiles.kt) がタイルを取り、取れないときだけ Overpass に問い合わせます。この章は、タイルを作って配るサーバーの側を読みます。

## 3 つ目のスタック

AI の中継（[8-9](09-ai-relay.md)）と同じく、タイルは **別の CDK のアプリ**（[infra/bin/tiles.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/bin/tiles.ts)）から配備する別のスタックです。

```ts
// The spot tiles are their own CDK app, so they deploy without the console's builds and keys:
// npx cdk -a "npx tsx bin/tiles.ts" deploy -c env=dev
const stack = new TilesStack(app, `YorisoiSpotTiles-${name}`, { /* … */ });
```

管理システムの画面のビルドや鍵がなくても配備でき、バッチの失敗が管理システムや中継を巻き込みません。[8-1](01-aws-basics.md) の図のとおり、このスタックの部品は、ほかの 2 つのスタックとつながっていません。

## Lambda ではなく Fargate

管理システムの処理は、すべて Lambda でした（[8-3](03-lambda-apigw.md)）。タイルを作るバッチは Lambda に収まりません。

| | Lambda の上限 | タイルのバッチ |
|---|---|---|
| 動いてよい時間 | 15 分 | 1 回目は約 32 分（ダウンロード約 9 分・絞り込み約 1.5 分・タイル作り約 3 分・書き出し約 18 分） |
| メモリ | 10GB | 16GB（タイルをメモリに持つ） |
| 使う道具 | 関数のコード | `osmium`（C++ のコマンド）・Python の pyosmium と shapely |

**ECS**（Elastic Container Service）はコンテナを動かすサービスで、**Fargate** はそのコンテナを動かす計算機を AWS に任せる形です。Lambda と同じくサーバーを自分で持ちませんが、時間の上限がなく、コンテナに入れればどんな道具でも使えます。動いた時間 × CPU とメモリの分だけ払い、終われば費用は止まります。

コンテナの中身は [tiles/Dockerfile](https://github.com/duwenji/yorisoi-console/blob/main/tiles/Dockerfile) です。

```dockerfile
FROM python:3.12-slim-bookworm
RUN apt-get update \
 && apt-get install -y --no-install-recommends osmium-tool curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
# …
CMD ["/app/build.sh"]
```

CDK では、タスクの大きさとコンテナを決めます（`tiles-stack.ts`）。

```ts
const task = new ecs.FargateTaskDefinition(this, 'Batch', {
  cpu: config.cpu,                       // 本番 4096（4 vCPU）、開発用 2048（2 vCPU）
  memoryLimitMiB: config.memoryMiB,      // 本番 16384（16GB）、開発用 8192（8GB）
  ephemeralStorageGiB: config.diskGiB,   // 40（抽出とタイルを置くディスク）
  runtimePlatform: { cpuArchitecture: ecs.CpuArchitecture.X86_64, operatingSystemFamily: ecs.OperatingSystemFamily.LINUX },
});
const container = task.addContainer('make', {
  // Built for x86-64 Fargate, whatever machine deploys it.
  image: ecs.ContainerImage.fromAsset(tilesDir, { platform: ecrAssets.Platform.LINUX_AMD64 }),
  logging: ecs.LogDrivers.awsLogs({ streamPrefix: 'tiles', logGroup: new logs.LogGroup(this, 'BatchLogs', { /* … */ }) }),
  environment: {
    BUCKET: bucket.bucketName,
    DISTRIBUTION_ID: distribution.distributionId,
    EXTRACT: config.extract,
    ...(config.prefectures ? { PREFECTURES: config.prefectures.join(' ') } : {}),
  },
});
```

- `ContainerImage.fromAsset(tilesDir)`: `tiles/` の Dockerfile から、配備のときにイメージを組み立てて ECR（コンテナの置き場）に上げる。だから配備には Docker が要る。合成（`cdk synth`）だけなら要らない
- `platform: LINUX_AMD64`: Apple Silicon などの Arm の PC から配備しても、x86-64 のイメージを作る
- 置き場所（バケット）と配信（CloudFront）の名前は、Lambda と同じく環境変数で渡す（[8-3](03-lambda-apigw.md)）。どの抽出を使うか（`EXTRACT`。本番は日本全体、開発用は関東）と、開発用で使う都道府県（`PREFECTURES`）も同じく渡す

権限も Lambda と同じ考え方です。タスクが引き受けるロールに、要るものだけを与えます。

```ts
bucket.grantReadWrite(task.taskRole);
bucket.grantDelete(task.taskRole);
task.taskRole.addToPrincipalPolicy(
  new iam.PolicyStatement({
    actions: ['cloudfront:CreateInvalidation'],
    resources: [`arn:${this.partition}:cloudfront::${this.account}:distribution/${distribution.distributionId}`],
  }),
);
```

キャッシュの無効化（[8-6](06-s3-cloudfront.md)）は、**自分の配信だけ** に絞っています（`Resource: "*"` にしない）。

## VPC: 公開サブネットだけ、NAT なし

Lambda と違い、Fargate のタスクは **VPC**（Virtual Private Cloud、AWS の中の自分専用の網）の中で動きます。タスクは Geofabrik から抽出をダウンロードし、S3 に書くので、インターネットへ出られる必要があります。

よくある作りは、タスクを **プライベートサブネット**（外から入れない網）に置き、**NAT ゲートウェイ** を通して外へ出す形です。ただ、NAT ゲートウェイは置いておくだけで月に数十 USD かかります。週に 30 分動くバッチのために払う額ではありません。

```ts
const vpc = new ec2.Vpc(this, 'Vpc', {
  maxAzs: 2,
  natGateways: 0,
  subnetConfiguration: [{ name: 'public', subnetType: ec2.SubnetType.PUBLIC }],
});
const securityGroup = new ec2.SecurityGroup(this, 'BatchSecurityGroup', { vpc, description: 'The spot tiles batch: out only', allowAllOutbound: true });
```

- **公開サブネットだけ** にし、タスクに公開 IP を付けて（下の `assignPublicIp: true`）、インターネットゲートウェイから直接出す
- **セキュリティグループ**（部品ごとの防火壁）は、出ていく通信だけを許し、入ってくる通信は 1 つも許さない。公開 IP があっても、外からタスクにはつながらない
- `natGateways: 0` は、CDK のテストでも守っている（下のハンズオン）

## 毎週動かす: EventBridge Scheduler

[8-3](03-lambda-apigw.md) で、毎日 03:00 に公開の Lambda を呼ぶ EventBridge Scheduler を見ました。ここでは、同じ Scheduler が **Fargate のタスクを動かします**。

```ts
new scheduler.Schedule(this, 'Weekly', {
  description: 'Make the spot tiles from the week’s OpenStreetMap (API-SPOT-TILES S-5)',
  enabled: config.scheduled,
  schedule: scheduler.ScheduleExpression.cron({ minute: '0', hour: config.schedule.hour, weekDay: config.schedule.weekDay, timeZone: TimeZone.ASIA_TOKYO }),
  target: new schedulerTargets.EcsRunFargateTask(cluster, {
    taskDefinition: task,
    assignPublicIp: true,
    vpcSubnets: { subnetType: ec2.SubnetType.PUBLIC },
    securityGroups: [securityGroup],
  }),
});
```

管理システムの `DailyPublish` と見比べてください。

| | 管理システムの `DailyPublish` | タイルの `Weekly` |
|---|---|---|
| 時刻の書き方 | `hour: '18'`（UTC）に「03:00 JST」とコメント | `hour: '3'` ＋ `timeZone: TimeZone.ASIA_TOKYO` |
| 動かすもの | Lambda（`LambdaInvoke`） | Fargate のタスク（`EcsRunFargateTask`）。網とセキュリティグループも渡す |

cron の時刻は、何も書かなければ UTC です。`timeZone` を書けば、日本時間のまま書けます。水曜 3:00 なのは、Geofabrik のその日の抽出が出そろったあとだからです（`tiles-config.ts` のコメント）。

`enabled: config.scheduled` は、開発用ではスケジュールを無効にして置くためです。開発用はアプリを試すときだけ手でタスクを動かし（`aws ecs run-task`）、データも関東の抽出だけにして、時間と費用を減らしています（console ARCH-001 A-30、`tiles-config.ts` の `scheduled`・`extract`・`prefectures`）。

## バッチがすること

タスクのコマンドは [tiles/build.sh](https://github.com/duwenji/yorisoi-console/blob/main/tiles/build.sh) です。4 つの段階ごとに、1 行の JSON をログに出します。

```sh
echo '{"event":"download"}'
curl -fsSL --retry 3 -A "$ua" -o japan.osm.pbf https://download.geofabrik.de/asia/japan-latest.osm.pbf
# …
echo '{"event":"filter"}'
osmium tags-filter japan.osm.pbf nwr/historic … --overwrite -o filtered.osm.pbf
echo '{"event":"make"}'
python /app/make_tiles.py filtered.osm.pbf japan.poly out --timestamp "$timestamp"
echo '{"event":"publish"}'
python /app/publish.py out ${PUBLISH_ARGS:-}
```

1. **download**: Geofabrik から日本の抽出を取る。`-A` で、だれが取りに来たかを名乗る
2. **filter**: `osmium tags-filter` で、アプリが探す種類（API-SPOT-TILES「抜き出しの条件」）だけに絞る
3. **make**: `make_tiles.py` で、geohash 5 桁ごとの JSON にする。抽出を読んでいる間に、スポットの Wikidata の値と、自治体が公開する地域の催しと、町名の読みも取る（下の「Wikidata の値を足す」「地域の催しを足す」「町名の読みを足す」）
4. **publish**: `publish.py` で、S3 に上げる

### 中身が変わったタイルだけ上げる

日本全体は約 49 万ファイルです。毎週全部を上げ直すと、S3 への書き込みの回数だけ費用がかかり、アプリも全部を取り直すことになります。[tiles/publish.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/publish.py) は、前回のタイルの中身のハッシュ（`_state/manifest.json`）と比べて、**変わったタイルだけ** を上げます。

```python
def changes(old: dict | None, new: dict) -> tuple[list[str], list[str]]:
    """The tiles to upload and the ones to delete."""
    before = (old or {}).get("tiles", {})
    upload = [k for k, h in new["tiles"].items() if before.get(k) != h]
    delete = [k for k in before if k not in new["tiles"]]
    return upload, delete

def put(key: str) -> None:
    body = (a.out / "v1" / f"{key}.json").read_bytes()
    # mtime=0: the same tile gzips to the same bytes.
    s3.put_object(
        Bucket=bucket, Key=f"v1/{key}.json", Body=gzip.compress(body, mtime=0),
        ContentType="application/json", ContentEncoding="gzip", CacheControl=CACHE_CONTROL,
    )
```

上げなかったタイルは、S3 の `ETag`（中身の指紋）が変わりません。アプリは端末に残したタイルを `If-None-Match` つきで取り直し、変わっていなければ `304`（中身なし）で済みます（S-8、[4-5](../04-outside/05-storage.md) のスポット検索のキャッシュ）。`gzip.compress(…, mtime=0)` は小さな工夫です。gzip は既定で圧縮した時刻を中に書くので、同じ中身でも圧縮するたびにバイト列が変わってしまいます。

上げ終えたら、`/v1/*` のキャッシュを CloudFront で無効化します（[8-6](06-s3-cloudfront.md)）。何も変わらなかった週は、無効化もしません。

### Wikidata の値を足す

OSM のスポットの多くには、`wikidata=Q1146088` のように Wikidata の項目への結び付きがあります。項目には、日本語の説明・読み・創建の年・文化財の指定・日本語版 Wikipedia の記事名・写真などがあります。バッチはそれを取り、タイルのスポットに `wikidata` として入れます（[platform REQ-WIKIDATA](https://github.com/duwenji/yorisoi-platform/blob/main/docs/requirements/REQ-WIKIDATA.md)）。アプリは、解説シートや AI の手がかり、写真に使い、自分では Wikidata に問い合わせません。

[tiles/wikidata.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/wikidata.py) の工夫は 3 つです。

- **変わった項目だけ取る**: 項目は日本全体で数万あり、全部を取ると 1〜2 時間かかります。そこで、まず各項目の最新の版の番号だけを 50 件ずつ聞き、前の週に残した番号（`_state/wikidata.json.gz`）と違う項目だけを取り直します。1 週間で編集される項目は 1 割もないので、毎週は数十分で済みます。タイルの「変わったものだけ上げる」と同じ考え方です
- **読み込みと同時に進める**: Wikidata を待つ間は CPU が空くので、`make_tiles.py` は別のスレッドで取りながら、抽出を読みます
- **公開の API の決まりを守る**: 名乗る `User-Agent` を付け、1 つずつ順に送り、`maxlag`（サーバーが遅れているときは断ってもらう印）を付けます。ただし Wikidata の `maxlag` は、検索サービスの遅れも数えます。これは編集するボットを抑えるためのものなので、読むだけのこのバッチは、その種類の遅れのときだけ `maxlag` を外して送り直します

OSM の結び付きが間違っていることもあります（像に、その人物の項目が付いているなど）。項目の種類が人・会社・市区町村だけのもの、項目の位置がスポットから 2 km より離れているものは使いません。

### 地域の催しを足す

アプリは、近くで今日開かれる祭りや朝市を雑談と予告の話題にします（[platform REQ-LOCAL-EVENTS](https://github.com/duwenji/yorisoi-platform/blob/main/docs/requirements/REQ-LOCAL-EVENTS.md)）。催しのもとは、自治体がオープンデータとして公開する「イベント一覧」の CSV です（デジタル庁の自治体標準オープンデータセット）。バッチは、スポットと同じ週 1 回の実行の中で、それを集めて `events` という 3 つ目の層にします。

```mermaid
flowchart LR
    CAT["データカタログ<br/>BODIK・東京都（CKAN）"] -->|"題名にイベントを含む CSV を探す"| GET["CSV を取る<br/>（ETag で変わったものだけ）"]
    GET --> ROW["行を読む<br/>日付・時刻・列の名前の違い"]
    ROW --> PICK["選ぶ<br/>30 日以内・立ち寄れる催しだけ"]
    PICK --> LOC["位置を決める<br/>緯度経度 → スポット → 住所"]
    LOC --> TILE["v1/events/{geohash}.json"]
```

コードは [tiles/events.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/events.py)（集める・位置を決める）、[tiles/event_rows.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/event_rows.py)（行の読み方と選び方）、[tiles/isj.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/isj.py)（住所から位置）、設定は [tiles/events_config.json](https://github.com/duwenji/yorisoi-console/blob/main/tiles/events_config.json) です。

- **探す**: データカタログは CKAN という仕組みで動いていて、`package_search` という API で検索できます。題名に「イベント」を含むデータセットを探し、1 年以上更新されていない CSV は取りません。自治体のサーバーに負担をかけないよう、同じサーバーには 1 つずつ、1 秒空けて送り、前の回の `ETag` を付けて変わっていないものは取り直しません
- **読む**: 標準の形でも、版によって列の名前が違い（`住所` と `所在地_連結表記`）、英語の列名で書かれた一覧もあります。日付も `2026/11/21`・`令和8年11月21日` などさまざまです。`event_rows.py` は、知っている書き方の違いを標準の名前にそろえ、日付が日まで分からない行（「4月下旬」など）は使いません
- **選ぶ**: 作った日から 30 日先までに開かれ、通りがかりに立ち寄れる催しだけを残します。定員や申し込みのある行、講座・相談・説明会のような言葉を含む行は外し、祭り・朝市・展示などの言葉を含む行を残します
- **位置を決める**: 緯度経度があればそれを、会場の名前と同じスポットが近くに 1 つだけあればその位置を使います。どちらもなければ、住所を国土交通省の位置参照情報（街区・大字の代表点の一覧）と照らして位置を求めます。番地まで合えば `point`、町の名前までしか合わなければ `area` とし、アプリは `area` の催しの距離や方角を言いません
- **配る**: 催しのあるタイルだけを置き、ないタイルは 404 にします。タイル全体は OSM と同じ ODbL で配りますが、催しの中身は自治体のライセンス（CC BY 4.0 など）のままなので、催しごとに `source`（自治体・データセット・ライセンス）を持たせ、`LICENSE.txt` に使ったデータセットの一覧を書きます
- **知らせる**: 毎回、残した数・外した数をデータセットごとに数え、SNS で運営にメールします。タスクのロールに SNS へ送る権限（`grantPublish`）と、宛先（環境変数 `TOPIC_ARN`）を渡しています

やってみると、使える行はとても少ないことが分かりました。2026 年 11 月の試しでは、約 200 の CSV・3,000 行あまりから、残ったのは全国で十数件でした。多くの自治体で一覧の更新が止まっていて、ほとんどの行が 30 日の外だったためです。オープンデータを使うときは、形が合っていても中身が新しいとは限らないことを覚えておいてください。

### 町名の読みを足す

読み上げエンジンは地名をよく読み違えます（足立区の大谷田は「おおやた」）。アプリは話す直前に地名をかなに置き換えるので（4-4「地名を土地の読みで」）、その読みの表の材料として、バッチは `base` のタイルに `places`（町名と読み）を入れます（[platform API-SPOT-TILES「町名の読み」](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-SPOT-TILES.md#町名の読み)）。

コードは [tiles/places.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/places.py) です。読みと位置は、別々のデータにしかありません。

- **読み**: 日本郵便の郵便番号データ（`utf_ken_all.zip`）。町域名とカナの読みがありますが、位置はありません
- **位置**: 催しにも使っている国土交通省の位置参照情報（大字・町丁目の代表点）。位置はありますが、読みはありません

2 つを、全国地方公共団体コード（5 桁）と町名（「大谷田一丁目」から丁目を除いた「大谷田」）で突き合わせます。同じ漢字の町名が全国にあり、場所で読みが違うので、町の代表点から 1 km 以内のタイルにだけ入れます。1 字の名前、読みが 2 つある名前、「中央」「本町」のようなふつうの言葉と重なる名前（`SKIP`）は入れません。読み違いを知らせられたら、`SKIP` に足して配備します。

郵便番号データは月に 1 回ほど更新され、取れない週もありえます。バッチは取れた zip と作った読みを `_state/places/` に残し、取れなかった週は前の週のものを使います。

Python のファイルを足したら、Docker イメージに入れるファイルの一覧（`Dockerfile` の `COPY`）にも足します。CI はイメージを作らないので、書き忘れると配備してから `ModuleNotFoundError` で止まります。`tiles/test/test_image.py` が、バッチが読み込むモジュールがすべて `COPY` にあるかを確かめています。

### 参考の文章を足す

AI がスポットや町の由来・歴史を話せるよう、バッチは `refs` の層（`v1/refs/<geohash>.json`）も作ります（[platform API-SPOT-TILES](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-SPOT-TILES.md) ST-15、REQ-SPOT-REFERENCES・REQ-RICH-TALK）。

- **Wikipedia**（[tiles/wikipedia.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/wikipedia.py)）: スポットと町・川・街道に結び付いた日本語版の記事から、冒頭の要約（`summary`）、「歴史」「由緒」などの節（`history`）、「伝承」「伝説」の節（`legend`）を切り出す。前の週と版（`revid`）が同じ記事は取り直さない
- **自治体の一覧**（[tiles/municipal.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/municipal.py)）: 催しと同じカタログから、観光施設一覧・文化財一覧を取り、200 m 以内の同じ名前のスポット 1 つに説明を結び付ける
- **町・川・街道**（[tiles/refs.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/refs.py)）: OSM の町（`place`）・川・街道のうち記事のあるものを `areas` に入れる。タイルは 5 km 四方ほどあるので、どこの町かが分かるよう、町は代表点、川と街道は線を約 200 m ごとに間引いた点（`points`）を一緒に書く。アプリはこの点で、近くの町・川だけを選ぶ（[3-4](../03-walk/04-maybe-talk.md)）

Wikipedia の文は CC BY-SA 4.0 なので、タイルには記事名・URL・ライセンスを一緒に入れ、アプリが発言の下に出典として出します。

### 準備役のためのファイル

準備役（[4-6](../04-outside/06-agent.md)）が使うファイルも、同じバケットに置き、同じ CloudFront で配ります（platform AGENT A-14・A-22・A-26・A-27）。作るきっかけと頻度は、データの変わり方に合わせて分けています。

| ファイル | 作るもの | いつ | 中身 |
|---|---|---|---|
| 市区町村の代表点 `municipality-points/{都道府県}.csv` | [tiles/municipality_points.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/municipality_points.py)（週 1 回のバッチの中） | 毎週 | 位置参照情報の大字・町丁目の代表点と、市区町村のコード・名前。アプリはこれで、座標を外に出さずに今いる市区町村を決める |
| 季節の観測 `season-obs/{寒候年}.json` | [tiles/season_obs.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/season_obs.py)（Lambda） | 1 時間ごと | 気象庁の防災情報 XML の「季節観測」（初雪・初霜）と「生物季節観測」（かえでの紅葉日など）、初冠雪 |
| 出どころの台帳の候補 | [tiles/ledger_candidates.py](https://github.com/duwenji/yorisoi-console/blob/main/tiles/ledger_candidates.py)（Fargate のタスク） | 年に 1 回（4 月 1 日） | 自治体の公式サイトと、そこで読む RSS・お知らせの一覧の **候補**。配らない。運営が画面で 1 行ずつ決めたものだけが台帳として配られる |

季節の観測だけを週 1 回のバッチから外し、小さな Lambda にしているのは、気象庁のフィード（`other_l.xml`）が 1 時間ごとに変わるからです。Fargate のタスクを毎時立ち上げるより、標準のライブラリだけで動く Lambda の方が速く安く済みます。気象庁は同じファイルを何度も取らないよう求めているので、一度取った電文は取り直しません（状態はバケットの `_state/` に残します）。3 時間続けて失敗したら、CloudWatch のアラームで運営にメールします（アプリは前の版のファイルを使い続けます）。

台帳の候補は、公式サイトの URL を **生成 AI に答えさせず**、Wikidata の「公式ウェブサイト」（P856）を団体コードで引いて、開けるか・題名に自治体の名前があるか・ドメインが自治体の形（`*.lg.jp` など）かを機械で確かめます。100 の市区町村の試しで、Wikidata はほぼすべて正しく、生成 AI の答えは 5〜7 割しか正しくありませんでした（AGENT A-22）。生成 AI は、規則で絞ったリンクに **番号で順位を付ける** ことだけに使います。自治体のサイトには、今も Shift_JIS で書かれた RSS があるので、文字コードはヘッダーと XML の宣言から読み分けます。

### 壊れたデータで差し替えない

Geofabrik の抽出が途中で切れていた、OSM で大きな削除があった、といったとき、そのまま差し替えると、アプリからスポットが消えてしまいます。`publish.py` は、前の週と比べて **タイルの枚数か要素の数が 1 割を超えて減っていたら、何も変えずに止まります**（S-6）。

```python
def dropped(old: dict | None, new: dict) -> str | None:
    """Why the new tiles look broken next to the old ones, if they do."""
    if not old:
        return None
    if len(new["tiles"]) < len(old["tiles"]) * (1 - MAX_DROP):
        return f"tiles dropped from {len(old['tiles'])} to {len(new['tiles'])}"
    # …

why = dropped(old, new)
if why and not a.force:
    print(json.dumps({"event": "not_published", "reason": why}), flush=True)
    return 2
```

終了コード `2` で止まるので、前の週のタイルがそのまま配られ続けます。減ったのが正しいと運営が確かめたときだけ、`PUBLISH_ARGS=--force` を渡して動かし直します（手順は [docs/operations/spot-tiles.md](https://github.com/duwenji/yorisoi-console/blob/main/docs/operations/spot-tiles.md)）。

## 失敗を拾う: EventBridge のルール

管理システムでは、Lambda の失敗の数（メトリクス）に CloudWatch の警報を付けました（[8-3](03-lambda-apigw.md)）。Fargate のタスクは、止まったときに **出来事（イベント）** を EventBridge に流します。それを **ルール** で拾って、SNS に渡します。

```ts
// A batch that fails, or refuses to publish because the tiles dropped (exit 2), tells the operator.
const alarms = new sns.Topic(this, 'Alarms', { displayName: `Yorisoi spot tiles (${config.name})` });
if (config.alarmEmail) alarms.addSubscription(new subscriptions.EmailSubscription(config.alarmEmail));
new events.Rule(this, 'BatchFailed', {
  description: 'The spot tiles batch stopped with an error; the previous tiles stay',
  eventPattern: {
    source: ['aws.ecs'],
    detailType: ['ECS Task State Change'],
    detail: {
      clusterArn: [cluster.clusterArn],
      lastStatus: ['STOPPED'],
      containers: { exitCode: [{ 'anything-but': 0 }] },
    },
  },
  targets: [new eventTargets.SnsTopic(alarms)],
});
```

「このクラスターのタスクが止まり（`STOPPED`）、コンテナの終了コードが `0` 以外」という形（**イベントパターン**）に合う出来事だけが、運営へのメールになります。ダウンロードの失敗（`set -eu` で `build.sh` が止まる）も、上の「減ったので差し替えない」（終了コード `2`）も、同じルールで拾えます。

## 配信: CloudFront と S3

置き場所と配信は、管理システムの公開用（[8-6](06-s3-cloudfront.md)）とほぼ同じです。バケットは公開せず、CloudFront だけが OAC で読みます。違うところが 3 つあります。

```ts
// LIST lets S3 answer 404 for a tile outside the range, as API-SPOT-TILES asks, not 403.
const distribution = new cloudfront.Distribution(this, 'Cdn', {
  defaultBehavior: {
    origin: origins.S3BucketOrigin.withOriginAccessControl(bucket, {
      originAccessLevels: [cloudfront.AccessLevel.READ, cloudfront.AccessLevel.LIST],
    }),
    // …
  },
  // The bucket's root would list its keys; show the license there instead.
  defaultRootObject: 'LICENSE.txt',
  enableLogging: false,
});
```

| 設定 | 理由 |
|---|---|
| `AccessLevel.LIST`（一覧も許す） | 一覧の権限がないと、S3 はないファイルに `403` を返す。日本の外のタイルには `404` を返す約束（API-SPOT-TILES）なので、一覧を許す。中身はすべて公開の OSM のデータで、隠すものがない |
| `defaultRootObject: 'LICENSE.txt'` | 根（`/`）を開くと、一覧ではなくライセンスと出典を出す（S-13、ODbL） |
| `enableLogging: false` | アクセスログを取らない。運営に届くのはタイルの番号（約 4km × 5km）と IP アドレスだけで、それも残さない（S-12） |

もう 1 つ、本番だけタイルを残します。

```ts
removalPolicy: config.retainTiles ? RemovalPolicy.RETAIN : RemovalPolicy.DESTROY,
autoDeleteObjects: !config.retainTiles,
```

開発用はスタックを消すとタイルも消え、本番は残ります（[8-2](02-cdk.md) の「消してよいもの、消してはいけないもの」）。

## 費用

| 項目 | 目安 |
|---|---|
| Fargate（4 vCPU・16GB を週に約 30 分） | 1 回 0.2 USD ほど |
| S3 への書き込み | 1 回目は約 49 万ファイルで 2〜3 USD。2 回目からは変わったタイルだけ |
| S3 の保存・CloudFront の配信 | 日本全体でも gzip 後で約 100MB（S-5）。配った量に応じて |
| VPC・NAT ゲートウェイ | 0（NAT を置かない） |

公開されている単価からの目安です。実際の額は、タグ `project=yorisoi-spot-tiles` で絞って請求の画面で見ます（[8-11](11-watch-and-cost.md)）。

## ハンズオン: タイルのスタックを合成して、守りを壊す

AWS のアカウントも Docker も要りません。以下は yorisoi-console のいちばん上のフォルダで実行します。

### 1. テンプレートを作る

```sh
cd /c/Dev/apps/yorisoi-console/infra
npx cdk synth -a "npx tsx bin/tiles.ts" -c env=dev -o ../.local/cdkout-tiles --quiet
cd ..
```

管理システムと違い、画面のビルドもルート鍵も要りません（別のアプリにした理由の 1 つです）。

### 2. 部品の一覧を数える

```sh
python -X utf8 - <<'EOF'
import json, collections
t = json.load(open('.local/cdkout-tiles/YorisoiSpotTiles-dev.template.json', encoding='utf-8'))
c = collections.Counter(r['Type'] for r in t['Resources'].values())
print(len(t['Resources']), 'resources')
for k, v in sorted(c.items(), key=lambda x: -x[1]): print(v, k)
EOF
```

```
34 resources
4 AWS::IAM::Role
3 AWS::IAM::Policy
2 AWS::EC2::Subnet
2 AWS::EC2::RouteTable
2 AWS::EC2::SubnetRouteTableAssociation
2 AWS::EC2::Route
1 AWS::S3::Bucket
…
1 AWS::EC2::VPC
1 AWS::EC2::InternetGateway
…
```

CDK の `new ec2.Vpc(…)` の 1 文が、VPC・サブネット 2 つ・ルートテーブル 2 つとその関連付け 2 つ・ルート 2 つ・インターネットゲートウェイとその取り付けの 11 個の部品になっています。`AWS::EC2::NatGateway` がないことも確かめてください。

### 3. スケジュールとルールを読む

```sh
python -X utf8 - <<'EOF'
import json
t = json.load(open('.local/cdkout-tiles/YorisoiSpotTiles-dev.template.json', encoding='utf-8'))
for r in t['Resources'].values():
    p = r.get('Properties', {})
    if r['Type'] == 'AWS::Scheduler::Schedule':
        print(p['ScheduleExpression'], p['ScheduleExpressionTimezone'], p['Target']['EcsParameters']['LaunchType'])
    if r['Type'] == 'AWS::Events::Rule':
        print(json.dumps(p['EventPattern'], ensure_ascii=False))
EOF
```

```
cron(0 3 ? * WED *) Asia/Tokyo FARGATE
{"source": ["aws.ecs"], "detail-type": ["ECS Task State Change"], "detail": {"clusterArn": [{"Fn::GetAtt": …}], "lastStatus": ["STOPPED"], "containers": {"exitCode": [{"anything-but": 0}]}}}
```

CDK の `weekDay: 'WED'` と `timeZone` が、cron の式とタイムゾーンになっています。

### 4. テストを流して、NAT の守りを壊す

```sh
npx vitest run infra/test/tiles-stack.test.ts
```

12 のテストが通ります。[infra/test/tiles-stack.test.ts](https://github.com/duwenji/yorisoi-console/blob/main/infra/test/tiles-stack.test.ts) の最後のテストが、NAT ゲートウェイがないことを守っています。

```ts
it('pays for no NAT gateway', () => {
  expect(Object.keys(prod.findResources('AWS::EC2::NatGateway'))).toHaveLength(0);
});
```

`infra/lib/tiles-stack.ts` の `natGateways: 0` を `1` にして、もう一度流します。

```
 × pays for no NAT gateway
AssertionError: expected [ Array(1) ] to have a length of +0 but got 1
      Tests  1 failed | 11 passed (12)
```

月に数十 USD かかる変更が、配備の前にテストで止まりました。確かめたら元に戻します。

```sh
git checkout infra/lib/tiles-stack.ts
```

## つまずきやすいところ

- **Lambda の 15 分を超える処理は、Fargate などに分ける**: 時間・メモリ・使う道具で選ぶ
- **NAT ゲートウェイは、置くだけで費用がかかる**: 外へ出るだけなら、公開サブネットと出るだけのセキュリティグループで足りることがある
- **cron は既定で UTC**: Scheduler なら `timeZone` を書く
- **gzip は時刻を中に書く**: 同じ中身を同じバイト列にしたいなら `mtime=0`
- **S3 は、一覧の権限がないとないファイルに 403 を返す**: 404 が欲しいなら一覧を許す（中身が公開してよいものに限る）
- **Fargate の失敗は、出来事で拾える**: メトリクスの警報だけでなく、EventBridge のルールも使う

## 確認問題

<details>
<summary>問 1. タイルを作るバッチを、Lambda ではなく Fargate で動かすのはなぜですか。</summary>

1 回目は約 32 分かかり、Lambda の 15 分を超えるからです。メモリも 16GB 要り（Lambda は 10GB まで）、`osmium` などのコマンドも使います。Fargate なら時間の上限がなく、コンテナに入れればどんな道具でも使えます。

</details>

<details>
<summary>問 2. VPC に NAT ゲートウェイを置かず、公開サブネットだけにしているのはなぜですか。外から攻撃されませんか。</summary>

NAT ゲートウェイは置くだけで月に数十 USD かかり、週に 30 分動くバッチには見合わないからです。タスクには公開 IP を付けますが、セキュリティグループが出ていく通信だけを許し、入ってくる通信を 1 つも許さないので、外からはつながりません。

</details>

<details>
<summary>問 3. 毎週全部のタイルを上げ直さず、中身が変わったものだけ上げるのはなぜですか。</summary>

S3 への書き込みの回数（約 49 万ファイル）の費用を抑えるためと、上げなかったタイルの `ETag` を変えないためです。`ETag` が変わらなければ、アプリは `If-None-Match` で取り直したときに `304` を受け取るだけで済み、中身を送らずに済みます。

</details>

<details>
<summary>問 4. タイルの数が前の週より 1 割を超えて減ったとき、バッチはどうしますか。運営はそれをどう知りますか。</summary>

何も変えずに終了コード `2` で止まり、前の週のタイルがそのまま配られ続けます。タスクが `0` 以外の終了コードで止まると、EventBridge のルールがその出来事を拾い、SNS から運営にメールが届きます。

</details>

<details>
<summary>問 5. 地域の催しの層では、催しのないタイルを置かず 404 にしています。base の層の 404 とは意味がどう違いますか。</summary>

`base`・`shops` の 404 は「日本の範囲の外」で、アプリはその検索を Overpass に問い合わせます。`events` の 404 は「そのタイルに催しがない」だけなので、アプリは催しがないものとして続け、Overpass には問い合わせません。催しのあるタイルはごく一部なので、空のタイルを全国に置かずに済みます。

</details>

---

前: [8-9 運営の AI の中継](09-ai-relay.md) ／ 次: [8-11 見張りと費用](11-watch-and-cost.md)
