# 5-1 Android に依存しない JVM ライブラリ

[目次](../README.md) ＞ 第 5 部 ＞ 5-1

## この章で学ぶこと

- コア（`core-format`・`core-prompt`・`core-walk-prompts`）とプロンプト・パック（yorisoi-sanpoguide の `prompts`）が何を持っていて、なぜアプリ本体から切り出したのか
- Android に依存しない作りにするための 3 つの工夫（差し替え口、`compileOnly`、クラスパスのリソース）
- ファイルの集まりを抽象化する `StationFiles` と、その 3 つの実装
- コードを「アプリの動きを変えずに」別のモジュールへ移すための進め方

> **フォルダ名について**: この部のフォルダ名 `05-station-format` の station は、コード上のチャンネルの名前 `Station` から来ています（[1-1](../01-kotlin-android/01-kotlin-syntax.md)）。中身はコア（yorisoi-platform）とプロンプト・パック（yorisoi-sanpoguide）です。

## 3 つの JVM モジュールが持っているもの

この部で扱うのは、Android に依存しない素の Kotlin（JVM）のモジュールのうち次の 4 つです（[1-2](../01-kotlin-android/02-gradle.md)）。コアの 3 つは yorisoi-platform に、プロンプト・パックは yorisoi-sanpoguide にあります。

| モジュール | パッケージ | 中身 | 章 |
|---|---|---|---|
| `core-format`（yorisoi-platform） | `io.github.duwenji.yorisoi.core.format` | チャンネルのパッケージの形式と確認（`StationValidator`・`StationManifest`・`Slot`・`PackageArchive`・`PublisherSignature`）、素材・きっかけ・見せ方の確認（`Cues`・`CollectionReferences`）、エコシステムの語彙と互換性の判定（`Ecosystem`）、リストの文書の確認（`ProviderDocuments`） | [5-2](02-package-format.md)・[6-5](../06-trust/05-verify-in-app.md) |
| 〃 | `…core.format.material` | 素材集の形式と確認、素材提供者の共通の形（`Collections`・`Resources`・`Producers`・`Regions`） | [5-4](04-materials-cues.md) |
| `core-prompt`（yorisoi-platform） | `io.github.duwenji.yorisoi.core.prompt` | プロンプトのテンプレートの仕組み（`PromptTemplates`）、どのアプリにも共通の枠（`CommonPrompts`） | [4-3](../04-outside/03-ai.md) |
| `core-walk-prompts`（yorisoi-platform） | `io.github.duwenji.yorisoi.core.walk.prompts` | 歩くアプリ（SanpoGuide・TabiGuide）のプロンプト・パックの形。ファイルの名前とスロットの差し込み方（`WalkPrompts`）、ファイルの読み方と枠の値（`WalkPromptPack`） | [4-3](../04-outside/03-ai.md) |
| `:prompts`（プロンプト・パック、yorisoi-sanpoguide） | `io.github.duwenji.yorisoi.sanpoguide.prompt` | SanpoGuide のプロンプト・パック（`Prompts`、`WalkPromptPack` を受け継ぐ）、組み込みのチャンネル（`BuiltInChannels`）、審査の見本の場面（`ReviewSamples`） | [4-3](../04-outside/03-ai.md) |
| 〃 | リソース | `sanpoguide/prompts/`（プロンプトの文面。準備役の `agent/` も）、`sanpoguide/channels/`（組み込みの 6 つのチャンネル） | [4-3](../04-outside/03-ai.md) |

コアは「チャンネルとは何か、どう確かめるか」という **エコシステム共通の決まりごと**、プロンプト・パックは「散歩の付き添いとして AI にどう話させるか」という **SanpoGuide の決まりごと** です。どちらにも、画面・位置情報・音・通信といった Android の機能は 1 つも入っていません。アプリ（`:app`）はプロンプト・パックに依存し、プロンプト・パックがコア（と、組み込みのチャンネルを読む `kit-channel`、準備役の `core-agent`・`core-web`）を `api` で引き連れてきます。

プロンプト・パックの Kotlin は、いまは 3 つのファイルだけです。ファイルの名前・読み方・スロットの差し込み方は、同じ歩くアプリの TabiGuide と共通なので `core-walk-prompts` に置き、SanpoGuide のプロンプト・パックは「どのフォルダの文面を読むか」と「枠に入れる値（散歩の連れ・スポット・80 字など）」だけを決めています。

## なぜ切り出したのか

理由は 2 つあります。

1. **管理システムでも同じコードを使うため**
2. **ほかの付き添いアプリ（自転車の CycleGuide・旅行者の TabiGuide）でもチャンネルを使うため**（ECOSYSTEM）

```mermaid
flowchart LR
    CORE["yorisoi-platform<br/>core-format・core-prompt<br/>core-walk-prompts<br/>（コア・素の JVM）"]
    PACK["yorisoi-sanpoguide<br/>:prompts<br/>（プロンプト・パック・素の JVM）"]
    TPACK["yorisoi-tabiguide<br/>:prompts<br/>（TabiGuide のプロンプト・パック）"]
    CPACK["yorisoi-cycleguide<br/>:prompts<br/>（CycleGuide のプロンプト・パック）"]
    CORE -->|"GitHub Packages<br/>api(libs.yorisoi.core.walk.prompts) など"| PACK
    CORE -->|"GitHub Packages"| TPACK
    CORE -->|"GitHub Packages"| CPACK
    PACK -->|"project(...)"| APP[":app<br/>散策ガイド"]
    TPACK -->|"project(...)"| TAPP[":app<br/>TabiGuide"]
    CPACK -->|"project(...)"| CAPP[":app<br/>CycleGuide"]
    CORE -->|"GitHub Packages<br/>io.github.duwenji.yorisoi:core-format"| VAL["yorisoi-console<br/>validator（Kotlin の Lambda）"]
    PACK -->|"GitHub Packages<br/>io.github.duwenji.yorisoi.sanpoguide:prompts"| VAL
    TPACK -->|"GitHub Packages<br/>io.github.duwenji.yorisoi.tabiguide:prompts"| VAL
    CPACK -->|"GitHub Packages<br/>io.github.duwenji.yorisoi.cycleguide:prompts"| VAL
```

チャンネル管理システムは、チャンネル提供者が申請したパッケージを機械で確かめ（機械審査）、運営のために「このチャンネルなら AI はこう話す」という見本のプロンプトを作ります。そのとき、アプリと **違うコード** で確かめると、次のような食い違いが起きます。

- 管理システムでは合格したのに、アプリでは読み込めない
- 審査で見た見本と、アプリが実際に AI に送るプロンプトが違う

[6-6](../06-trust/06-same-rules.md) で見たとおり、食い違いを防ぐいちばん確かな方法は **同じコードを使う** ことです。そのためには、そのコードが Android の上でも、AWS の Lambda（普通の JVM）の上でも動く必要があります。だからコアとプロンプト・パックは、Android に依存しない素の Kotlin（JVM）のライブラリになっています。

2 つ目の理由で、コアとプロンプト・パックを分けています。チャンネルの形式はどのアプリでも同じなのでコアに、散歩の場面の見本や SanpoGuide のプロンプトの文面はそのアプリのものなのでプロンプト・パックに置きます。CycleGuide と TabiGuide も、同じコアに自分のプロンプト・パック（yorisoi-cycleguide・yorisoi-tabiguide の `prompts`）を足しています。管理システムは、チャンネルの過ごし方（`activities`）を見て、散歩なら SanpoGuide の、自転車なら CycleGuide の、旅行なら TabiGuide のプロンプト・パックで見本を作ります（いくつもなら、そのすべて）。パッケージ名も、コアとキットは `io.github.duwenji.yorisoi.core.*`・`io.github.duwenji.yorisoi.kit.*`、プロンプト・パックとアプリは `io.github.duwenji.yorisoi.sanpoguide.*` と分けています（ECOSYSTEM E-22）。

Android の部品（見た目・音声・地図・AI の呼び出し・アプリ内の購入・その場の素材・季節の歌など）は、同じく yorisoi-platform の **キット**（`kit-ui`・`kit-voice`・`kit-llm`・`kit-billing`・`kit-geo`・`kit-mood`・`kit-local-materials`・`kit-songs`）にあります。3 つのアプリに共通の土台（`kit-app`）と、歩くアプリの散歩そのもの（サービス・画面・判断、`kit-walk`）も Android のキットです（[5-5](05-second-app.md)）。話す判断のルールとゲート・散歩の記録（`kit-companion`）、アプリの中のチャンネル（取り込み・素材・きっかけ、`kit-channel`）、暦（`kit-calendar`）、準備役を動かす部品（`kit-web`・`kit-agent`・`kit-agent-tools`、[4-6](../04-outside/06-agent.md)）もキットで、こちらは素の JVM です。準備役の部品が素の JVM なのは、管理システムの機械審査が、アプリと同じコードで準備役を動かすためです。キットもコアと一緒に GitHub Packages に公開していて、3 つのアプリが同じキットを使います。

## Android に依存しないための 3 つの工夫

### 工夫 1: Android が要るところは差し替え口にする

署名の確認には Ed25519 が要ります。でも Android 8〜12 には Ed25519 がなく、Tink が要りました。Tink の Android 版をコアに入れると、管理システムでは使えません。

そこで `core-format` は、確認の約束（`Ed25519Verifier`）だけを決め、実装は使う側が渡します（[PublisherSignature.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-format/src/main/kotlin/io/github/duwenji/yorisoi/core/format/PublisherSignature.kt)、[6-5](../06-trust/05-verify-in-app.md)）。

```kotlin
fun interface Ed25519Verifier {
    fun verify(publicKey: ByteArray, message: ByteArray, signature: ByteArray): Boolean
}
```

| 使う側 | 渡す実装 |
|---|---|
| アプリ（Android 8 以上） | `TinkEd25519`（`kit-channel` にある。Tink は `compileOnly` で、使うアプリが入れる） |
| 管理システムの機械審査（Java 17） | `JcaEd25519`（`core-format` の `PublisherSignature.kt` にある、Java 標準の暗号） |

[2-3](../02-compose/03-manual-di.md) の「依存を外から渡す」は、テストのためだけでなく、**同じコードを違う環境で使うため** にも役立つわけです。

### 工夫 2: 環境が持っているものは compileOnly にする

JSON を読むのに `org.json` を使っています。ところが `org.json` は Android に最初から入っています。ライブラリに同梱すると、アプリの中で 2 つがぶつかります（lint の `DuplicatePlatformClasses`）。

```kotlin
// core-format/build.gradle.kts（yorisoi-platform）
dependencies {
    // Android ships org.json; bundling the jar into the app would clash with it
    // (lint: DuplicatePlatformClasses). Other users add it themselves.
    compileOnly(libs.json)
    // …
}
```

`compileOnly` は「コンパイルのときだけ使い、配るもの（jar や、使う側の依存）には含めない」という指定です（[1-2](../01-kotlin-android/02-gradle.md)）。`libs.json` は、版をそろえるためのバージョンカタログ（`gradle/libs.versions.toml`）の名前です。

| 使う側 | `org.json` はどこから |
|---|---|
| アプリ | Android に最初から入っている |
| 管理システムの `validator` | 自分で `implementation("org.json:json:20240303")` を足す |
| コアの単体テスト | `testImplementation` で足している |

管理システムの [validator/build.gradle.kts](https://github.com/duwenji/yorisoi-console/blob/main/validator/build.gradle.kts) には、そのとおりのコメントがあります。

```kotlin
implementation("io.github.duwenji.yorisoi:core-format:2.105.1")
implementation("io.github.duwenji.yorisoi.sanpoguide:prompts:6.0.1")
implementation("io.github.duwenji.yorisoi.cycleguide:prompts:0.23.0")
implementation("io.github.duwenji.yorisoi.tabiguide:prompts:0.1.2")
// …
// core-format leaves org.json to its users (Android ships one).
implementation("org.json:json:20240303")
```

ハンズオンで、できあがった jar に `org.json` が入っていないことを確かめます。

### 工夫 3: ファイルは Android の仕組みではなく、クラスパスから読む

Android のアプリでは、ファイルを `assets/` に置き、`AssetManager` で読むのがふつうです。でも `AssetManager` は Android にしかないので、管理システムでは使えません。

そこで、プロンプトの文面や組み込みのチャンネルは、JVM のモジュール（プロンプト・パック）の **リソース**（`src/main/resources/`）に置き、Java の標準の仕組み（クラスパス）で読みます。読み方は core-walk-prompts の [WalkPromptPack.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-walk-prompts/src/main/kotlin/io/github/duwenji/yorisoi/core/walk/prompts/WalkPromptPack.kt) にあります。

```kotlin
abstract class WalkPromptPack(val resourceDir: String, val frame: CommonPrompts.Frame) {
    /** The prompt files bundled with the pack, with the shared frame's (`common/`). */
    fun fromResources(): PromptTemplates = CommonPrompts.templates { name ->
        val path = "$resourceDir/$name.md"
        val stream = javaClass.classLoader.getResourceAsStream(path)
            ?: throw IllegalArgumentException("No prompt file $path")
        stream.bufferedReader(Charsets.UTF_8).use { it.readText() }
    }
    // …
}
```

SanpoGuide のプロンプト・パックの [Prompts.kt](https://github.com/duwenji/yorisoi-sanpoguide/blob/main/prompts/src/main/kotlin/io/github/duwenji/yorisoi/sanpoguide/prompt/Prompts.kt) は、これを受け継いだ `object` です。

```kotlin
object Prompts : WalkPromptPack(
    "sanpoguide/prompts",
    CommonPrompts.Frame(
        mode = CommonPrompts.Mode.WALK,
        listening = "イヤホンで音声として聞きながら歩いている",
        companionRole = "散歩の連れ",
        placeWord = "スポット",
        maxChars = 80,
        guideLength = "",
    ),
)
```

`classLoader.getResourceAsStream(パス)` は、jar（アプリなら APK）の中に同梱されたファイルを読む、Java の標準の書き方です。Android でも普通の JVM でも同じように動きます。`PromptTemplates`（テンプレートの仕組み）は `core-prompt` にあり、どこからファイルを読むかは使う側が渡します。工夫 1 と同じ形です。`javaClass` は受け継いだ側（`Prompts`）のクラスになるので、SanpoGuide のプロンプト・パックの jar の中のファイルが見つかります。共通の枠（`common/`）は `CommonPrompts.templates` が core-prompt の jar から足します。

[1-4](../01-kotlin-android/04-signing-apk.md) で APK の中を見たとき、`sanpoguide/` というフォルダがありました。これがプロンプト・パックのリソースです。

#### フォルダの中身を一覧できない問題

ただし、クラスパスのリソースには弱点があります。**フォルダの中にどんなファイルがあるかを一覧できない** のです（jar や APK の中は、普通のフォルダではないため）。組み込みのチャンネルを読むには、`history/` の中にどんなファイルがあるかを知る必要があります。

そこで、ビルドのときにファイルの一覧（`index.txt`）を作って一緒に入れています。[1-2](../01-kotlin-android/02-gradle.md) で見た自作のタスク `channelIndex` です（`prompts/build.gradle.kts`）。読む側は、kit-channel の [ResourceChannels.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-channel/src/main/kotlin/io/github/duwenji/yorisoi/kit/channel/ResourceChannels.kt) です。

```kotlin
/**
 * … A jar (or an APK) can't list a resource folder, so the app's build writes every file under
 * [resourceDir], one relative path per line, to [index].
 */
open class ResourceChannels(val resourceDir: String, val standardId: String, val ids: List<String>) {
    val index: String get() = "$resourceDir/index.txt"
    // …
}
```

## ファイルの集まりを抽象化する: StationFiles

チャンネルのファイルは、いろいろな場所から来ます。

| どこから | 例 |
|---|---|
| 普通のフォルダ | 単体テストで、ソースのフォルダを直接読む |
| クラスパスのリソース | アプリや機械審査で、組み込みのチャンネルを読む |
| ZIP の中身（メモリ） | 第三者のチャンネルのパッケージを展開したもの |

確かめる側（`StationValidator`）が、それぞれの読み方を知っていたら大変です。そこで「ファイルの一覧と、ファイルの中身を返す」という約束だけを決めています（[StationFiles.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-format/src/main/kotlin/io/github/duwenji/yorisoi/core/format/StationFiles.kt)）。

```kotlin
/** The files of one channel, by path relative to its root (`channel.json`, `prompts/...`). */
interface StationFiles {
    /** Every file's relative path, with `/` separators. */
    fun list(): List<String>

    /** The file's bytes, or null if there is no such file. */
    fun read(path: String): ByteArray?
}
```

| 実装 | 場所 | 中身 |
|---|---|---|
| `DirectoryStationFiles` | `core-format` の `StationFiles.kt` | 普通のフォルダを `File` で読む |
| `Resources`（外からは見えない） | kit-channel の `ResourceChannels.kt` | クラスパスのリソースを、`index.txt` の一覧で読む |
| `MemoryStationFiles` | `core-format` の `PackageArchive.kt` | ZIP を展開した中身（`Map<String, ByteArray>`）を返す |

`StationValidator.check(files, …)` は、`StationFiles` さえ受け取れば、どこから来たファイルでも同じように確かめられます。リソースを読む仕組みは kit-channel にあり、どのフォルダのどのチャンネルを読むかは、アプリのプロンプト・パックが決めます（下で見ます）。3 つのアプリは、同じ仕組みで、それぞれ自分の組み込みのチャンネルを読みます。

### 組み込みのチャンネルも同じ確認を通す

プロンプト・パックの [BuiltInChannels.kt](https://github.com/duwenji/yorisoi-sanpoguide/blob/main/prompts/src/main/kotlin/io/github/duwenji/yorisoi/sanpoguide/prompt/BuiltInChannels.kt) は、どこに・どのチャンネルがあるかを決めるだけです。

```kotlin
object BuiltInChannels : ResourceChannels(
    resourceDir = "sanpoguide/channels",
    standardId = "standard",
    ids = listOf("standard", "history", "nature", "gourmet", "shopping", "quiet"),
)
```

読んで確かめるのは、kit-channel の `ResourceChannels.read` です。

```kotlin
/** Reads and checks the built-in channel in [files]; a rejection means the app's own files are wrong. */
fun read(id: String, files: StationFiles): StationPackage =
    when (val result = StationValidator.check(files, StationOrigin.BUILT_IN)) {
        is StationCheck.Ok -> result.station.also { /* … */ }
        // Fail loudly rather than run with a broken channel.
        is StationCheck.Rejected -> error("Built-in channel \"$id\" is invalid: ${result.code.json} ${result.detail}")
    }
```

`ResourceChannels` は、リソースを `javaClass.classLoader` で読みます。`BuiltInChannels` は `ResourceChannels` を受け継いだ `object` なので、`javaClass` はプロンプト・パックのクラスになり、プロンプト・パックの jar の中のリソースが見つかります。

アプリに入っている 6 つのチャンネルも、**第三者のパッケージとまったく同じ形** で置き、**同じ確認** を通しています（署名だけは要らない）。コメントのとおり、形式の間違いは、まず自分の組み込みのチャンネルで見つかります。そして組み込みのチャンネルが確認に落ちたら、静かに続けず、はっきり止めます（"Fail loudly"）。自分のファイルが壊れているということだからです。

## 動きを変えずに切り出す

アプリの中にあるコードとファイルを別のモジュールに移すのは、アプリの動きを変えてはいけない **リファクタリング** です。小さな手順に分け、手順ごとに「何で確かめるか」を決めて進めます。プロンプトを移す場合なら、たとえば次のようになります。

| 手順 | 内容 | 確かめ方 |
|---|---|---|
| 0 | 改行を LF に固定する | テストが通る |
| 1 | `PromptTemplates`・`Prompts` を移す | テストを移して通す |
| 2 | プロンプトのファイルと組み込みのチャンネルを移す | 全チャンネルのプロンプトと見本が、移す前と **1 文字も変わらない** |
| 3 | スロットの差し込み方を移す（いまは core-walk-prompts の `WalkPrompts`） | 同じ比較 |
| 4 | 公開する | ローカルに公開して、jar と `org.json` だけで見本を作れるか確かめる |

手順 2 の「1 文字も変わらない」が要です。移す前に、全部のプロンプトを描き出して保存しておき、移したあとに描き出した結果と比べます。1 文字でも違えば、動きが変わったということです。[4-3](../04-outside/03-ai.md) で見た `PromptFilesTest` の見本の書き出し（`build/prompt-samples/`）や、プロンプト・パックの `PromptGoldenTest` は、こうした比較のためのものです。

もう 1 つ大事なのは、**端末に保存したものの名前**（設定のキー・通知のチャンネル ID・Keystore の鍵の名前など）を変えないことです。パッケージを移すと、クラス名から作った名前が変わってしまうことがあります。名前が変わると、更新した散策者の設定や保存した API キーが読めなくなります。そこで、名前が変わらないことを確かめるテスト（`StoredNamesTest`・`KeyCipherTest`）を先に置いてから移します。

手順 0 の改行にも理由があります。Windows（`core.autocrlf=true`）で取り出すと、組み込みのチャンネルのファイルの改行が CRLF になり、**自分の確認**（スロットに CR があれば拒む、[5-2](02-package-format.md)）に落ちます。そこで `.gitattributes` で LF に固定しています（[0-3](../00-overview/03-setup.md)）。

## ハンズオン: jar の中を確かめる

### 1. Android の SDK なしでテストを流す

```sh
cd /c/Dev/apps/yorisoi-platform
./gradlew :core-format:test
cd ../yorisoi-sanpoguide
./gradlew :prompts:test
```

どちらも素の JVM のモジュールなので、Android の SDK やエミュレータがなくてもテストを流せます（[0-3](../00-overview/03-setup.md)）。

### 2. jar を作って中を見る

```sh
./gradlew :prompts:jar
ls prompts/build/libs/
cd ../yorisoi-platform
./gradlew :core-format:jar
ls core-format/build/libs/
```

`prompts-<版>.jar` と `core-format-<版>.jar` のように、それぞれの `gradle.properties` の版（yorisoi-sanpoguide は `sanpoguidePromptsVersion`、yorisoi-platform は `yorisoiVersion`）が付いた jar ができます（前の版の jar が残っていることもあります）。下のコマンドは、版を `gradle.properties` から読んでいます。

まずプロンプト・パックの中です。

```sh
PV=$(grep '^sanpoguidePromptsVersion=' ../yorisoi-sanpoguide/gradle.properties | cut -d= -f2)
P=../yorisoi-sanpoguide/prompts/build/libs/prompts-$PV.jar
unzip -l "$P" | awk '{print $4}' | sed 's#^\([^/]*/[^/]*/[^/]*\)/.*#\1/…#' | sort | uniq -c | sort -rn | head -10
```

```
     60 sanpoguide/prompts/fallback/…
     15 sanpoguide/prompts/companion/…
     10 io/github/duwenji/…
      9 sanpoguide/channels/standard/…
      9 sanpoguide/channels/shopping/…
      9 sanpoguide/channels/nature/…
      9 sanpoguide/channels/history/…
      9 sanpoguide/channels/gourmet/…
      3 sanpoguide/prompts/guide/…
      3 sanpoguide/prompts/connection_test/…
```

- `io/github/duwenji/…`: コンパイルした Kotlin のクラス。読み方と組み立て方は core-walk-prompts にあるので、少ない
- `sanpoguide/prompts/fallback/…`: AI が使えないときの文面。日本語のほかに `en/`・`ko/`・`zh-Hans/` があるので多い
- `sanpoguide/prompts/…`・`sanpoguide/channels/…`: リソース。プロンプトの文面と、組み込みのチャンネル

`index.txt` も入っていることを確かめましょう。

```sh
unzip -p "$P" sanpoguide/channels/index.txt | head -3
```

```
gourmet/channel.json
gourmet/prompts/companion/persona.md
gourmet/prompts/companion/topics.md
```

### 3. org.json が入っていないことを確かめる

コアの jar を見ます。

```sh
V=$(grep '^yorisoiVersion=' gradle.properties | cut -d= -f2)
J=core-format/build/libs/core-format-$V.jar
unzip -l "$J" | grep -c "io/github/duwenji/yorisoi/core"
unzip -l "$J" | grep -c "org/json"
```

```
147
0
```

クラスはすべて `io/github/duwenji/yorisoi/core/…` の下にあり、リソースはありません。`compileOnly` にしたので、jar に `org.json` は入っていません。使う側（アプリは Android の、機械審査は自分で足した `org.json`）を使います。

## つまずきやすいところ

- **Android の API を使ったら、管理システムで使えなくなる**: コアとプロンプト・パックに `android.*` の import を足してはいけない。Android が要るところは差し替え口にする（Android の部品はキットへ）
- **どのアプリにも共通か、SanpoGuide だけのものかで置き場所を決める**: チャンネルの形式はコア、散歩のプロンプトや見本はプロンプト・パック
- **環境が持っているライブラリを同梱しない**: `compileOnly` にして、使う側に任せる
- **リソースのフォルダは一覧できない**: 一覧が要るなら、ビルドのときに作って同梱する
- **切り出しは小さな手順で、手順ごとに確かめる**: 動きが変わっていないことを、比べられる形（描き出した結果など）で確かめる。端末に保存したものの名前は変えない

## 確認問題

<details>
<summary>問 1. コアとプロンプト・パックを Android のライブラリ（<code>com.android.library</code>）にしなかったのはなぜですか。</summary>

管理システムの機械審査（AWS Lambda、普通の JVM）でも同じコードを使うためです。Android のライブラリは Android の上でしか使えません。素の JVM のライブラリなら、Android のアプリからも、普通の JVM からも使えます。

</details>

<details>
<summary>問 2. 組み込みのチャンネルのファイルを、アプリの <code>assets/</code> ではなくプロンプト・パックのリソースに置いているのはなぜですか。</summary>

`assets/` は Android の `AssetManager` でしか読めませんが、リソースはクラスパスから読めるので、管理システムでも同じファイルを使えるからです。管理システムは、組み込みの「標準」チャンネルで、第三者のチャンネルの空いたスロットを埋めて見本を作ります。

</details>

<details>
<summary>問 3. コア（<code>core-format</code>・<code>core-prompt</code>）とプロンプト・パックを分けているのはなぜですか。</summary>

チャンネルの形式は、SanpoGuide のほかの付き添いアプリ（自転車の CycleGuide・旅行者の TabiGuide）でも同じものを使うので、アプリをまたぐコアに置きます。一方、散歩のプロンプトの文面や場面の見本は SanpoGuide だけのものなので、プロンプト・パックに置きます。こうすると、ほかのアプリは自分のプロンプト・パックを作るだけで、同じコアとチャンネルを使えます（ECOSYSTEM）。実際に CycleGuide と TabiGuide は、それぞれのリポジトリに自分のプロンプト・パックを持っています。

</details>

<details>
<summary>問 4. 組み込みのチャンネルが確認に落ちたとき、静かに続けずにエラーで止めるのはなぜですか。</summary>

組み込みのチャンネルはアプリ自身のファイルなので、確認に落ちるのはアプリのファイルが壊れているということだからです。壊れたまま動かすより、はっきり止めて、開発のうちに気づけるようにしています。

</details>

---

前: 第 4 部 [4-6 準備役: AI に道具を使わせる](../04-outside/06-agent.md) ／ 次: [5-2 チャンネル・パッケージの形式](02-package-format.md)
