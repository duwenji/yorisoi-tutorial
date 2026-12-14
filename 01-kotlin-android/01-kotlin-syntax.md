# 1-1 Kotlin の文法

[目次](../README.md) ＞ 第 1 部 ＞ 1-1

## この章で学ぶこと

- 散策ガイドのコードを読むのに必要な Kotlin の文法
- Java や JavaScript・TypeScript との違い
- とくに大事な **null 安全** と、`!!` の危うさ

文法を網羅はしません。散策ガイドに実際に出てくる書き方を、実際のコードで見ていきます。散策ガイドの中身（話の決め方・設定・画面など）の多くは、旅行ガイド（TabiGuide）と共有するキット **kit-walk**（yorisoi-platform）にあります。この章のコードも、ほとんどが kit-walk のものです（[0-4](../00-overview/04-reading-the-repos.md)）。

## Kotlin とは

Kotlin は JetBrains が作ったプログラミング言語で、Android の開発では Google が第一の言語として勧めています。Java と同じ JVM の上で動き、Java のライブラリをそのまま使えます。そのうえで、Java より短く書け、**null による事故が起きにくい** ように作られています。

散策ガイドは Kotlin 2.2 で書かれています。

## 試しながら読むには

この章の短い例は、インストールなしで [Kotlin Playground](https://play.kotlinlang.org/)（ブラウザで Kotlin を動かせる公式のサイト）に貼れば動きます。手元の散策ガイドのコードは、章末のハンズオンで動かします。

## 変数: `val` と `var`

```kotlin
val name = "鎌倉歴史散歩"   // 変えられない（再代入できない）
var count = 0              // 変えられる
count += 1
```

- `val` は再代入できない変数、`var` はできる変数です。**迷ったら `val`** が Kotlin の習慣で、散策ガイドのコードもほとんどが `val` です
- 型は書かなくても推論されます。書くときは `val name: String = "…"` のように名前の後ろに書きます（TypeScript と同じ並び）

## 関数

```kotlin
fun distanceLabel(meters: Int): String {
    return "${meters}m"
}

// 本体が式 1 つなら、= で書ける
fun distanceLabel(meters: Int) = "${meters}m"
```

- `fun 名前(引数: 型): 戻り値の型` の形です
- `"${式}"` で文字列に値を埋め込めます。変数 1 つなら `"$name"` でも書けます
- 引数には **既定値** を付けられ、呼ぶときに **名前で指定** もできます

実際のコード（[FacilityAdvisorTest.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/test/kotlin/io/github/duwenji/yorisoi/kit/walk/companion/FacilityAdvisorTest.kt)）:

```kotlin
private fun pick(
    nearby: List<Pair<Facility, Float>>,
    elapsedMin: Long,
    weather: Weather? = mild,
    mentioned: Set<String> = emptySet(),
    lastAt: Map<FacilityNeed, Long> = emptyMap(),
) = FacilityAdvisor.pick(nearby, elapsedMin * minute, weather, mentioned, lastAt, now)

// 呼ぶ側: 必要な引数だけを名前つきで渡す
pick(listOf(vending to 20f), elapsedMin = 20, weather = hot)
```

`weather`・`mentioned`・`lastAt` には既定値があるので、省略できます。Java のように、引数の組み合わせごとに関数を何個も書く必要がありません。

`vending to 20f` は `Pair(vending, 20f)`（2 つの値の組）を作る書き方です。`20f` は `Float` 型の 20 です。

## null 安全

Kotlin でいちばん大事な仕組みです。

### null になりうる型と、ならない型

```kotlin
val a: String = "鎌倉"     // null は入れられない
val b: String? = null      // ? を付けると null も入れられる
```

型の後ろに `?` を付けた型だけが null を持てます。**`String` 型の変数は絶対に null にならない** とコンパイラが保証するので、Java でよくある NullPointerException（null の変数を使って落ちる事故）が、`?` の付いていない型では起きません。

散策ガイドの [Poi.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/Poi.kt)（スポット）では:

```kotlin
data class Poi(
    val id: String,
    val name: String,
    // …
    /** Outline for spots mapped as areas or lines; null for points. [lat]/[lon] is then its center. */
    val shape: Shape? = null,
)
```

スポットには名前が必ずあり（`String`）、形（公園の境界など）はないこともある（`Shape?`）。型を見るだけで、どの値が欠けうるかが分かります。

### null になりうる値の扱い方

`?` の付いた値は、そのままでは使えません。コンパイラが「null かもしれないよ」と止めます。扱い方は次のとおりです。

| 書き方 | 意味 | 例 |
|---|---|---|
| `if (x != null)` | null でないと確かめたら、その中では普通に使える | `if (shape != null) shape.isArea` |
| `x?.y` | x が null なら、全体が null になる | `shape?.isArea` |
| `x ?: 代わり` | x が null なら、代わりの値を使う（エルビス演算子） | `name ?: "名前なし"` |
| `x?.let { … }` | x が null でないときだけ、ブロックを実行する | 下の例 |
| `x!!` | 「null ではない」と断言する。**null なら落ちる** | テストのコードなど |

[Poi.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/Poi.kt) の `distanceFrom` から:

```kotlin
fun distanceFrom(location: Location): Float {
    shape?.let { return it.distanceM(location.latitude, location.longitude).toFloat() }
    val result = FloatArray(1)
    Location.distanceBetween(location.latitude, location.longitude, lat, lon, result)
    return result[0]
}
```

形があれば（`shape` が null でなければ）境界までの距離を返し、なければ中心の点までの距離を計算します。`let` のブロックの中では、null でないと分かった値を `it` で受け取ります。

[Thresholds](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/Threshold.kt) の `get` から:

```kotlin
operator fun get(t: Threshold): Int = (values[t] ?: t.default).coerceIn(t.min, t.max)
```

散策者が設定した値（`values[t]`、設定していなければ null）があればそれを、なければ既定値を使い、範囲に収めます。

### `!!` は「ここで落ちてよい」という宣言

`!!` は、null 安全をわざと外す書き方です。null だったらその場で NullPointerException で落ちます。散策ガイドでは主にテストのコードで使われています。テストなら、期待した値が返らなかったときに落ちるのは正しい振る舞いだからです。章末のハンズオンで、実際に `!!` で落ちるところを見ます。

## クラス

### データクラス

値をまとめて持つだけのクラスは `data class` にします。

```kotlin
data class Facility(val id: String, val kind: FacilityKind, val lat: Double, val lon: Double, val name: String?)
```

これだけで、次のものが自動で作られます。

- 中身で比べる `==`（Java の `equals`）
- 中身を表示する `toString()`（`Facility(id=t, kind=TOILETS, …)`）
- 一部だけ変えた写しを作る `copy`

`copy` は散策ガイドでよく使われます。[Thresholds](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/Threshold.kt) の `with`:

```kotlin
fun with(t: Threshold, value: Int) = copy(values = values + (t to value))
```

自分を書き換えず、`values` だけを変えた **新しい** `Thresholds` を返します。値を書き換えずに新しく作る書き方は、第 2 部の画面の状態の扱いでも大事になります。

### 列挙型（enum）

決まった選択肢は `enum class` にします。Kotlin の enum は、それぞれの値に項目を持たせられます。雰囲気の季節（[Mood.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-mood/src/main/java/io/github/duwenji/yorisoi/kit/mood/Mood.kt)）:

```kotlin
enum class Season(val label: String) {
    SPRING("春"), SUMMER("夏"), AUTUMN("秋"), WINTER("冬");

    companion object {
        /** [month] is 1..12. */
        fun of(month: Int) = when (month) {
            in 3..5 -> SPRING
            in 6..8 -> SUMMER
            in 9..11 -> AUTUMN
            else -> WINTER
        }
        // …
    }
}
```

値ごとに、画面やプロンプトに出す日本語（`label`）を持っています。`entries` と書くと全部の値の一覧が取れます。

設定のしきい値（[Threshold.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/Threshold.kt)）も enum で、項目ごとに見出し・単位・既定値・範囲を持っています。設定画面は、この一覧から自動で作られます。

### `companion object` と `object`

- `companion object { … }` の中に書いたものは、インスタンスを作らずに `Season.of(…)` のように呼べます。Java の `static` に近いものです
- `object 名前 { … }` は、インスタンスが 1 つだけのクラスを定義します。状態を持たない処理をまとめるのに使います（例: `object FacilityAdvisor`）

### sealed: 種類が決まっている型

「散歩で起きたこと」には、開始・再訪・休憩・天気の急変・終了…と決まった種類があります。[WalkCompanion.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/companion/WalkCompanion.kt):

```kotlin
sealed interface TalkEvent {
    data object Start : TalkEvent
    data class Revisit(val poi: Poi, val pastVisits: List<SpotVisit>) : TalkEvent
    data object Milestone : TalkEvent
    data class Rest(val minutes: Int) : TalkEvent
    data class Sunset(val minutes: Int) : TalkEvent
    data class WeatherTurn(val change: WeatherChange) : TalkEvent
    data class NearFacility(val advice: FacilityAdvice, val direction: String?) : TalkEvent
    data class Finish(val walk: WalkRecord) : TalkEvent
    data class Preview(val poi: Poi, val distanceM: Int, val direction: String?) : TalkEvent
    // … 催しの予告（EventPreview）・雑談（Chat・Chats）
}
```

`sealed` は「この型の種類は、ここに書いたものだけ」という意味です。enum と違い、種類ごとに違う項目を持てます（休憩なら分数、天気の急変なら変化の内容）。

## `when`: 種類ごとに分ける

`when` は Java の `switch` を強くしたもので、値を返す **式** です。

```kotlin
private fun kindOf(event: TalkEvent) = when (event) {
    TalkEvent.Start -> WalkPrompts.Event.START
    is TalkEvent.Revisit -> WalkPrompts.Event.REVISIT
    TalkEvent.Milestone -> WalkPrompts.Event.MILESTONE
    is TalkEvent.Rest -> WalkPrompts.Event.REST
    is TalkEvent.Sunset -> WalkPrompts.Event.SUNSET
    is TalkEvent.WeatherTurn -> WalkPrompts.Event.WEATHER_CHANGE
    is TalkEvent.NearFacility -> WalkPrompts.Event.FACILITY
    is TalkEvent.Finish -> WalkPrompts.Event.FINISH
    is TalkEvent.Preview -> WalkPrompts.Event.PREVIEW
    is TalkEvent.EventPreview -> WalkPrompts.Event.EVENT_PREVIEW
    is TalkEvent.Chat, is TalkEvent.Chats -> WalkPrompts.Event.CHAT
}
```

`TalkEvent` が `sealed` なので、コンパイラは種類が全部でいくつあるか知っています。**1 つでも書き忘れるとコンパイルエラー** になります。新しい種類の出来事を足したとき、扱いを書き忘れた場所をコンパイラが全部教えてくれます。`else` を書かないのはそのためです（`else` を書くと、この確認が働かなくなります）。

`is TalkEvent.Chat, is TalkEvent.Chats` のように、`,` で区切ると 1 つの枝で複数の種類を受けられます。`is TalkEvent.Revisit` は「`Revisit` 型なら」という意味で、その枝の中では `event` を `Revisit` として使えます（スマートキャスト）。

## ラムダとコレクション

`{ … }` で書く小さな関数を **ラムダ** と呼びます。リストの操作でよく使います。

```kotlin
val names = facilities.filter { it.kind == FacilityKind.BENCH }.map { it.name ?: "ベンチ" }
```

- 引数が 1 つのラムダでは、その引数を `it` で受け取れます
- 最後の引数がラムダなら、`( )` の外に出して書けます（`filter { … }`）
- よく使う操作: `filter`（絞り込む）、`map`（変換する）、`firstOrNull`（最初の 1 つ、なければ null）、`any`（1 つでも当てはまるか）、`sortedBy`（並べ替える）

JavaScript の `array.filter(x => …).map(x => …)` とほぼ同じ感覚で読めます。

## スコープ関数: `let`・`apply`・`run`

オブジェクトに対して、ブロックの中でまとめて処理する関数です。最初は戸惑いやすいので、散策ガイドに出てくるものだけ挙げます。

| 関数 | ブロックの中での対象 | 返すもの | よくある使い道 |
|---|---|---|---|
| `x?.let { … }` | `it` | ブロックの結果 | null でないときだけ処理する |
| `x.apply { … }` | `this`（省略できる） | x 自身 | 作ったオブジェクトの設定をまとめる |
| `x.run { … }` | `this` | ブロックの結果 | オブジェクトを使って値を計算する |

[WalkApplication.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/app/WalkApplication.kt)（散策ガイドの `SanpoApp` が継ぐ `Application`）の `apply`:

```kotlin
getSystemService(NotificationManager::class.java).apply {
    createNotificationChannel(
        NotificationChannel(CHANNEL_CUE, texts.getString(R.string.notif_channel_cue), NotificationManager.IMPORTANCE_HIGH).apply {
            description = texts.getString(R.string.notif_channel_cue_note)
        }
    )
    createNotificationChannel(
        NotificationChannel(CHANNEL_WALK, texts.getString(R.string.notif_channel_walk), NotificationManager.IMPORTANCE_LOW)
    )
    // …
}
```

ブロックの中では `this` が `NotificationManager` なので、`manager.createNotificationChannel(…)` の `manager.` を省けます。内側の `NotificationChannel(…).apply { description = … }` も同じ形で、作った通知のチャンネルに説明を付けてから渡しています。

## 拡張関数

既存のクラスに、外から関数を足したように見せる書き方です。[ChannelStore.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-channel/src/main/kotlin/io/github/duwenji/yorisoi/kit/channel/remote/ChannelStore.kt) から:

```kotlin
private fun JSONObject.str(key: String): String? = if (has(key) && !isNull(key)) getString(key) else null
```

`JSONObject` は org.json のクラス（Android には標準で入っている）で、書き換えられません。それでも、こう書くと `json.str("name")` のように、まるで `JSONObject` の関数のように呼べます。中では `this` が `JSONObject` です。`private` なので、このファイルの中だけで使えます。

## Java・TypeScript との対応表

| やりたいこと | Kotlin | Java | TypeScript |
|---|---|---|---|
| 変わらない変数 | `val x = 1` | `final int x = 1;` | `const x = 1` |
| null を許す型 | `String?` | （区別しない） | `string \| null` |
| 値の組のクラス | `data class P(val a: Int)` | `record P(int a)` | `interface P { a: number }` |
| 種類ごとの分岐 | `when (x) { … }` | `switch` | `switch` |
| 文字列の埋め込み | `"$a ${b + 1}"` | `"" + a + (b + 1)` | `` `${a} ${b + 1}` `` |
| ラムダ | `{ x -> x * 2 }` | `x -> x * 2` | `x => x * 2` |
| static | `companion object` | `static` | `static` |

## ハンズオン: 散策ガイドのテストを動かして壊す

散策ガイドの「施設の案内」の判定（kit-walk の [FacilityAdvisor.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/companion/FacilityAdvisor.kt)）には、Android に依存しない単体テストがあります。

### 1. テストを流す

```sh
cd /c/Dev/apps/yorisoi-platform
./gradlew :kit-walk:testDebugUnitTest --tests '*FacilityAdvisorTest*'
```

`BUILD SUCCESSFUL` になれば、8 件のテストが通っています。

### 2. テストを読む

[FacilityAdvisorTest.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/test/kotlin/io/github/duwenji/yorisoi/kit/walk/companion/FacilityAdvisorTest.kt) を開き、この章の文法を探してみてください。

```kotlin
@Test
fun `a close toilet comes up after walking a while`() {
    assertNull(pick(listOf(toilet to 150f), elapsedMin = 30))
    val advice = pick(listOf(toilet to 90f), elapsedMin = 30)!!
    assertEquals(FacilityNeed.TOILET, advice.need)
    assertEquals(90, advice.distanceM)
}
```

- 関数名を `` ` `` で囲むと、空白を含む文章を名前にできます。テストでよく使う書き方です
- 「30 分歩いたとき、150m 先のトイレは案内しない。90m 先なら案内する」という意味です
- `pick(…)` は `FacilityAdvice?`（null かもしれない）を返します。`!!` で「ここは必ず案内が返るはず」と断言しています

### 3. 既定値を変えて、壊す

[Threshold.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/Threshold.kt) で、トイレを案内する距離の既定値を探します。

```kotlin
TOILET_RADIUS_M(
    Words("トイレの案内", "Toilets", "厕所提示", "화장실 안내"),
    Words("案内する距離", "Distance told about", "提示的距离", "안내할 거리"),
    Words("m", "m", "m", "m"),
    100, 20, 500,
),
```

見出し・項目・単位は、4 つの言語（日本語・英語・中国語・韓国語）の言い方を `Words` で持っています。続く 3 つの数が、既定値・最小・最大です。`100` を `80` に変えて保存し、もう一度テストを流します。

```
8 tests completed, 1 failed
```

レポート（`kit-walk/build/reports/tests/testDebugUnitTest/index.html`）を開くと、`a close toilet comes up after walking a while` が **NullPointerException** で落ちています。

案内する距離が 80m になったので、90m 先のトイレは案内されなくなり、`pick(…)` が null を返しました。そこに `!!` が付いていたので、その場で落ちたのです。`!!` が「null ならここで落ちる」という宣言であることが、よく分かる例です。

### 4. 元に戻す

```sh
git checkout -- kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/Threshold.kt
git status
```

`git status` に何も出なければ元どおりです。

## つまずきやすいところ

- **`!!` を気軽に使わない**: コンパイラの null の確認を黙らせるだけで、null が来れば落ちます。本体のコードでは `?.`・`?:`・`let` で扱います
- **`when` に `else` を書かない**: sealed や enum を分けるときに `else` を書くと、種類を足したときの書き忘れをコンパイラが見つけられなくなります
- **`data class` の `==` は中身で比べる**: 同じ中身の別のインスタンスでも `true` になります。同じインスタンスかを比べたいときは `===` です

## 確認問題

<details>
<summary>問 1. <code>val shape: Shape?</code> のとき、<code>shape.isArea</code> と書くとどうなりますか。どう書けばよいですか。</summary>

コンパイルエラーになります（null かもしれない値をそのまま使えない）。`shape?.isArea`（null なら全体が null）や、`shape?.isArea == true`（null なら false 扱い）のように書きます。散策ガイドの `Poi.isInside` は後者の書き方です。

</details>

<details>
<summary>問 2. <code>TalkEvent</code> に新しい種類 <code>Rainbow</code> を足すと、<code>kindOf</code> はどうなりますか。</summary>

`when` に `Rainbow` の枝がないので、コンパイルエラーになります。`TalkEvent` が sealed なので、コンパイラが種類の書き忘れを見つけてくれます。

</details>

<details>
<summary>問 3. <code>thresholds.with(Threshold.TOILET_RADIUS_M, 80)</code> を呼んだあと、<code>thresholds</code> の中身は変わっていますか。</summary>

変わっていません。`with` は `copy` で新しい `Thresholds` を作って返すだけです。使うには、戻り値を受け取る必要があります。

</details>

---

次: [1-2 Gradle とビルド](02-gradle.md)
