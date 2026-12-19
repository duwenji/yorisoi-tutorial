# 3-4 「いま何を話すか」の判定

[目次](../README.md) ＞ 第 3 部 ＞ 3-4

## この章で学ぶこと

- 散策ガイドの心臓部 `maybeTalk()` と `TalkDecider` が、何をどの順番で判断しているか
- 優先順位を「上から順に、最初に当たった 1 つだけ」で表す書き方（ルールの一覧とゲート）
- 話しすぎを防ぐしくみ（話している最中・間隔・1 回だけ）
- 判断を「場面を値で書いて、決まりを当てる」純粋な部品にして、場面ごとにテストする作り
- enum の **並び順** に意味を持たせる書き方と、その危うさ

## maybeTalk はいつ呼ばれるか

[WalkService.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/service/WalkService.kt) の `maybeTalk()` は、次の 3 つのときに呼ばれます。

| きっかけ | 場所 | 章 |
|---|---|---|
| 位置が届いたとき（10 秒・10m ごと） | `onLocation` | [3-3](03-location-sensors.md) |
| 3 秒ごとのタイマー（立ち止まっていても） | `startTicker` | [3-1](01-coroutines.md) |
| 散歩の途中でチャンネルを変えたとき | `watchStations` | [3-2](02-service.md) |

呼ばれるたびに、「今、話すべきことがあるか」を上から順に調べ、**最初に当たった 1 つだけ** を話します。何も当たらなければ、何も話しません。

調べるのは `maybeTalk` 自身ではなく、[TalkDecider.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/companion/TalkDecider.kt) の `TalkDecider` です。判断は、場面ごとにテストできるよう `maybeTalk` の外に出してあります。

## 全体の流れ

[yorisoi-sanpoguide/docs/design/architecture.md](https://github.com/duwenji/yorisoi-sanpoguide/blob/main/docs/design/architecture.md) の図 2 にも同じ流れが描かれています。

```mermaid
flowchart TB
    G0{"話している最中？"} -->|はい| X["何もしない"]
    G0 -->|いいえ| W{"① 天気の急変"}
    W -->|当たり| TW["警告（雷なら音つき通知も）"]
    W --> P{"② チャンネルを変えた直後のあいさつ"}
    P -->|当たり| TP["あいさつ（AI なし）"]
    P --> RG{"③ 地域のチャンネルの知らせ"}
    RG -->|当たり| TRG["知らせ（AI なし）"]
    RG --> PS{"④ 予告したスポットに<br/>100m まで近づいた"}
    PS -->|当たり| TS
    PS --> S{"④ 60m 以内の未案内のスポット<br/>（止まっていない・切り替え直後でない・スポットの間隔）"}
    S -->|当たり| TS["解説・再訪の一言"]
    S --> CP{"⑤ チャンネルが<br/>きっかけを置いた地点"}
    CP -->|当たり| TCP["きっかけの素材"]
    CP --> PV{"⑥ 少し先の見どころ・今日の催し"}
    PV -->|当たり| TPV["予告"]
    PV --> SU{"⑦ 日の入りの 30〜5 分前"}
    SU -->|当たり| TSU["日の入りの一言"]
    SU --> GAP{"話し終わってから<br/>黙る時間がたったか"}
    GAP -->|いいえ| X
    GAP --> F{"⑧ 状況に合った施設<br/>（乗り物の中では出さない）"}
    F -->|当たり| TF["施設の案内"]
    F --> CS{"⑨ きっかけを置いたスポット"}
    CS -->|当たり| TCS["きっかけの素材"]
    CS --> JS{"切り替えの直後 1 分？"}
    JS -->|はい| X
    JS --> R{"⑩ 4 分とどまった"}
    R -->|当たり| TR["休憩の一言"]
    R --> M{"⑪ 距離・時間の区切り"}
    M -->|当たり| TM["区切りの一言 ＋ 途中の保存"]
    M --> C{"⑫ 雑談"}
    C -->|当たり| TC["チャンネルの合間の素材<br/>または 雑談・季節の歌"]
    C --> X
```

## 上から順に、最初の 1 つだけ

`maybeTalk` は 3 つのことをします。**今の様子を集める**（`situation`）、**何を話すか決めてもらう**（`TalkDecider.decide`）、**決まったことを実行する**（`when`）。

```kotlin
private suspend fun maybeTalk() {
    val s = session ?: return
    // The silence counts from when the air went free (platform REQ-NEARBY-TALK D-7・F-41).
    val now = System.currentTimeMillis()
    // … オンエアが空いた時刻を記録する（noteAir）…
    val location = lastLocation ?: return
    // Let the current line finish before starting another.
    if (app.speaker.isSpeaking) return
    val station = app.stations.current.value

    val situation = situation(s, location, station, now)
    // … 少し先のスポットの解説を、着く前に作って確かめておく（4-3）…
    val decision = TalkDecider.decide(situation)
    // A season's song plays to its end (30〜60 s): the rest waits for it, but a turn in the weather (platform REQ-NEARBY-TALK F-25).
    if (app.songPlayer.isPlaying && decision !is TalkDecision.WeatherTurn) return
    // … スポットや天気の話になったら、取り置いた雑談を捨てる。話の続きがあれば先に話す …
    when (decision) {
        is TalkDecision.WeatherTurn -> talk { /* … 警告を話す … */ }
        is TalkDecision.Greeting -> talk { /* … あいさつ … */ }
        is TalkDecision.Spot -> talk {
            s.lastSpotTalkAt = now
            talkAboutSpot(s, decision.poi, decision.distanceM)
        }
        // … Regional・SpotCue・PointCue・Preview・EventPreview・Sunset・NearFacility・Rest・Milestone・Checkpoint・Chat …
        TalkDecision.Nothing -> Unit
    }
}
```

決める側の `TalkDecider` は、**ルールの一覧** です。上から順に聞いていき、最初に「話す」と答えたルールの結果を返します。

```kotlin
object TalkDecider {
    /** The walk's rules, in the order they are asked. [TalkRule.safety]: a channel can't switch it off. */
    val rules: List<Rule> = listOf(
        // A turn in the weather comes first, regardless of the talk level: it's about safety.
        Rule("weather", safety = true) { s -> /* … */ },
        // The user just switched channels: the new one says hello before anything else. No AI, so it's instant.
        Rule("greeting") { s -> s.pendingGreeting?.let { TalkDecision.Greeting(it, s.pendingSelect) } },
        Rule("regional") { s -> s.regionalNotice?.let(TalkDecision::Regional) },
        Rule("previewed spot", setOf(WalkGate.MOVING, WalkGate.SETTLED)) { s -> /* … */ },
        Rule("spot", setOf(WalkGate.SPOT_GAP, WalkGate.MOVING, WalkGate.SETTLED)) { s -> /* … */ },
        Rule("point", setOf(WalkGate.MOVING, WalkGate.SETTLED)) { s -> /* … */ },
        Rule("preview", setOf(WalkGate.SPOT_GAP, WalkGate.MOVING, WalkGate.SETTLED)) { s -> /* … */ },
        Rule("sunset", safety = true) { s -> /* … */ },
        // From here on the small-talk gap holds. Facilities still come up right after a switch.
        Rule("facility", setOf(WalkGate.CHAT_GAP, WalkGate.ON_FOOT), safety = true) { s -> /* … */ },
        Rule("cued spot", setOf(WalkGate.CHAT_GAP, WalkGate.MOVING, WalkGate.SETTLED)) { s -> /* … */ },
        Rule("rest", setOf(WalkGate.CHAT_GAP, WalkGate.SETTLED, WalkGate.ON_FOOT)) { s -> /* … */ },
        Rule("milestone", setOf(WalkGate.CHAT_GAP, WalkGate.SETTLED)) { s -> /* … */ },
        Rule("chat", setOf(WalkGate.CHAT_GAP, WalkGate.SETTLED)) { s -> /* … */ },
    )

    private val engine = TalkEngine(rules, TalkDecision.Nothing)

    fun decide(s: TalkSituation): TalkDecision = engine.decide(s)
}
```

この書き方の良いところは、**一覧の上下の並びが、そのまま優先順位になる** ことです。「天気の急変は、スポットの案内より先」という決まりは、`weather` のルールが `spot` のルールより上に書いてある、という事実だけで表されています。優先順位を変えたければ、行の順番を入れ替えます。

[2-4](../02-compose/04-theme-mood.md) の `paletteFor` の `when`（上から順に当てはまる色を選ぶ）と同じ考え方を、もっと大きな規模で使っているわけです。

### ルールを聞く仕組み: TalkEngine とゲート

一覧を上から聞く仕組みそのものは、キット `kit-companion` の [TalkEngine.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-companion/src/main/kotlin/io/github/duwenji/yorisoi/kit/companion/TalkEngine.kt) にあります。サイクリングの伴走など、ほかの付き添いアプリでも使えるように、散歩のことを何も知らない形で書いてあります。

```kotlin
class TalkEngine<S : TalkGates<G>, D : Any, G>(val rules: List<TalkRule<S, D, G>>, private val nothing: D) {
    fun decide(situation: S): D {
        for (rule in rules) {
            if (rule.gates.all(situation::isOpen)) rule.decide(situation)?.let { return it }
        }
        return nothing
    }
}
```

**ゲート**（`gates`）は、「このルールを聞いてよいか」の条件です。散歩のゲートは 5 つです（`WalkGate`）。

| ゲート | 開いている条件 | 使うルール |
|---|---|---|
| `SPOT_GAP` | 前のスポットの案内から、頻度の設定の間隔がたった | スポット・予告 |
| `CHAT_GAP` | オンエアでなく、話し終わって（オンエアが空いて）から黙る時間がたった | 施設・きっかけのスポット・休憩・区切り・雑談 |
| `MOVING` | 2 分以上とどまっていない | スポット・地点・予告・きっかけのスポット |
| `SETTLED` | チャンネルを変えた直後（1 分）でない | スポット・地点・予告・きっかけのスポット・休憩・区切り・雑談 |
| `ON_FOOT` | 乗り物に乗っていない（[3-3](03-location-sensors.md) の `RidingDetector`） | 施設・休憩 |

ゲートの意味（何分を「間隔」とするか）はアプリが決め、`TalkSituation.isOpen` に書きます。エンジンは「全部のゲートが開いているルールだけ聞く」ことしか知りません。

`safety = true` は「チャンネルが止められない」ルールの印です（天気・日の入り・施設）。どのチャンネルでも、安全のための知らせは同じに出ます。

### 様子を値で集める: TalkSituation

`TalkDecider` が読むのは `TalkSituation` という **ただの値** です。今の時刻・天気・チャンネルの設定・近くのスポット（距離・この散歩で話したか・前の散歩で訪れたか・チャンネルのきっかけ）・施設・散歩の記録（距離・休憩の時間・前に話した時刻…）が入っています。`maybeTalk` の `situation(…)` が、毎回これを集めます。

```kotlin
/**
 * Everything [TalkDecider] reads, as plain values gathered by the walk service each time.
 * No Android types, so a scene can be written down in a unit test.
 */
data class TalkSituation(
    val now: Long,
    val weather: Weather?,
    val limits: Thresholds,
    val level: TalkLevel,
    // …
    val spots: List<NearbySpot>,
    // …
    val justSwitched: Boolean,
) : TalkGates<WalkGate> { /* … isOpen … */ }
```

コメントのとおり、Android の型を 1 つも含みません。だから単体テストで「雷雨が 20 分後に来て、近くにスポットもあり、前の発言から 1 分」という **場面を値で書いて**、`TalkDecider.decide` が何を返すかを確かめられます（`TalkDeciderTest`、52 件）。

## ルールを上から見る

### ① 天気の急変（いつでも最優先）

```kotlin
// A turn in the weather comes first, regardless of the talk level: it's about safety.
Rule("weather", safety = true) { s ->
    val change = s.weather?.let { WeatherChangeDetector.detect(it, s.now, s.limits) }
    val warnedAt = change?.let { s.weatherWarnedAt[it.kind] }
    change?.takeIf { warnedAt == null || s.now - warnedAt >= s.limits.ms(Threshold.WEATHER_REPEAT_MIN) }
        ?.let(TalkDecision::WeatherTurn)
},
```

決まったら、`maybeTalk` がこう実行します。

```kotlin
is TalkDecision.WeatherTurn -> talk {
    val change = decision.change
    // A thunderstorm warning also covers the rain that comes with it.
    WeatherChangeKind.entries.filter { it >= change.kind }.forEach { s.weatherWarnedAt[it] = now }
    val line = app.narration.line(TalkEvent.WeatherTurn(change), s, weather)
    // Without earphones the spoken warning goes unheard; lightning is worth a sound.
    if (change.kind == WeatherChangeKind.THUNDER) {
        getSystemService(NotificationManager::class.java).notify(ALERT_NOTIFICATION_ID, alertNotification(CueShow.textOf(line).orEmpty()))
    }
    speakLine(line)
}
```

- 安全に関わるので、ゲートがありません。**話しかけの頻度の設定（控えめ・ふつう・おしゃべり）に関係なく** 話します
- 同じ種類の予告は、設定の間隔（既定 60 分）をあけます（`weatherWarnedAt`）
- 「近いうちに崩れるか」の判断は、`WeatherChangeDetector` という別の部品に任せています（下で見ます）
- 決めるのは `TalkDecider`、記録を書き換え・話し・通知するのは `maybeTalk`、と役割が分かれています

### ② チャンネルを変えた直後のあいさつ

```kotlin
// The user just switched channels: the new one says hello before anything else. No AI, so it's instant.
Rule("greeting") { s -> s.pendingGreeting?.let { TalkDecision.Greeting(it, s.pendingSelect) } },
```

チャンネルのあいさつは、チャンネルのパッケージに書かれた決まった文（AI を使わない）なので、すぐに話せます。`maybeTalk` は、あいさつのあとに、そのチャンネルが「選ばれたとき」のきっかけ（`event: select`）に決めた素材があれば、続けて出します（`decision.select`）。

### ③ 地域のチャンネルの知らせ

```kotlin
// A regional channel here: told once, before the spots, as it's about how to be guided here. No AI, so it's
// instant and the sunset and facilities follow straight after (platform REQ-REGIONAL-CHANNELS D-10).
Rule("regional") { s -> s.regionalNotice?.let(TalkDecision::Regional) },
```

今いる場所に、その地域のためのチャンネル（浅草界隈ガイドなど）があれば、「このあたりには、こんなチャンネルがあります」と 1 回だけ知らせます。決まった文なので、すぐに話せます。

### ④ 近くのスポット

```kotlin
Rule("spot", setOf(WalkGate.SPOT_GAP, WalkGate.MOVING, WalkGate.SETTLED)) { s ->
    // A spot a cue names is waited for, near or a little ahead: another's talk now would take its time (the
    // "cued spot" rule below; REQ-CHANNEL-CONTROLS F-7・F-8).
    if (s.cuedAhead || cuedNear(s) != null) return@Rule null
    val nearby = s.spots
        .filter { !it.alreadyThisWalk && it.distanceM <= ANNOUNCE_RADIUS_M }
        // On a train or a bus, only what can be seen from the window (platform RIDING R-13).
        .filter { !(s.transit && s.riding) || seenFromVehicle(it.poi) }
        // Not again the day after, unless the plan points at it.
        .filter { !it.visitedRecently || it.planned }
        .sortedBy { it.distanceM }
    // One spot per tick, by distance from the user (spots' distances to each other don't matter).
    SpotChooser.pick(
            nearby.map { SpotCandidate(it.poi, it.distanceM, it.visitedBefore, planned = it.planned) },
            s.preferredCategories, s.skippedCategories,
            newSpots = TalkEventKind.SPOT in s.events, revisits = TalkEventKind.REVISIT in s.events,
            landmarks = s.landmarksFirst, onlyLandmarks = s.landmarksFirst && s.landmarkNear,
        )?.let { chosen ->
            // A plan can't jump ahead of an active point cue; ordinary spot ordering stays unchanged.
            s.pointCue?.takeIf { chosen.planned }?.let(TalkDecision::PointCue)
                ?: TalkDecision.Spot(chosen.poi, chosen.distanceM.toInt())
        }
},
```

コレクションの操作（[1-1](../01-kotlin-android/01-kotlin-syntax.md)）で、候補を絞り込んでいます。

1. **チャンネルがきっかけを置いたスポットが、近くか少し先にあれば、ここでは話さない**（`cuedAhead`・`cuedNear`）。第三者のチャンネルは「このスポットに来たら、この素材を出す」と決められます（[0-1](../00-overview/01-what-we-build.md)）。ほかのスポットの話を始めると、その時間を取ってしまうので、⑨ のルールに任せます
2. この散歩でまだ話していないスポット（`alreadyThisWalk`）。電車やバスに乗っている間（開始プランで移動の手段に「電車やバスも」を選び、乗り物と判定された間。`transit`・`riding`）は、窓から見える話題になりそうなもの（`seenFromVehicle`。⑥ の予告と同じ `notability` 2 以上）だけ。前日などに訪れたばかりのものは、計画に入れていなければ外す（`visitedRecently`）
3. 60m 以内のもの。近い順に並べる
4. どれを話すかは `SpotChooser` に任せる。過去の散歩で訪れたか（再訪か、`visitedBefore`）と、散歩の前に散策者が「寄りたい」と計画に入れたか（`planned`）も渡す。チャンネルが名所を先にする設定（`landmarksFirst`）なら、それも渡す
5. 計画に入れたスポットは `SpotChooser` で先に選ばれる。ただし、チャンネルがきっかけを置いた地点（⑤）に来ているときは、そちらを先に話す

ゲートの意味も大事です。

- **立ち止まっている間は、次々に案内しない**（`MOVING`）: 寺の境内で 2 分立ち止まったら、周りのスポットを片っ端から案内するのではなく、休憩の一言の出番かもしれない
- **スポットの案内どうしの間隔**（`SPOT_GAP`）: スポットが密集した通りで、講義のようにならないように

`SpotChooser.pick` は、計画に入れたスポットを先にし、そのうえでチャンネルの好み（歴史探訪なら寺社を先に、など）と、そのスポットの「話題になりそうか」（日本語版 Wikipedia の記事があるか、国の文化財に指定されているか、など。kit-geo の `Poi.notability`）で点数をつけ、点数が同じなら近い順に 1 つ選びます。選ばれなかった候補は、間隔がたったあとの判断で、まだ近くにいれば選ばれます。

`spot` のすぐ上には、もう 1 つ `previewed spot` のルールがあります。⑥ で予告したスポットに 100m まで近づいたら（`previewed`・`PREVIEWED_REACH_M`）、スポットの案内どうしの間隔（`SPOT_GAP`）を待たずに話します。予告したときに間隔の時計がまた動き出すので、待っていると、自転車の速さでは間隔が明ける前にスポットを通り過ぎてしまいます。60m より少し広いのは、道が見どころの脇を通ることがあるからです。

```kotlin
Rule("previewed spot", setOf(WalkGate.MOVING, WalkGate.SETTLED)) { s ->
    if (TalkEventKind.SPOT !in s.events || cuedNear(s) != null) return@Rule null
    s.spots.filter { it.previewed && !it.alreadyThisWalk && it.cue == null && it.distanceM <= PREVIEWED_REACH_M }
        .minByOrNull { it.distanceM }
        ?.let { TalkDecision.Spot(it.poi, it.distanceM.toInt()) }
},
```

きっかけを探すのは `CueFinder`（`situation` を集めるときに呼ぶ）、見つかったきっかけの素材を用意するのは `CuePresenter`、通知やカードで見せるのは `CueShow` です（どれも `WalkApplication` が作ります。[2-3](../02-compose/03-manual-di.md)）。「同じきっかけを 1 回の散歩で何度も出さない」などの記録（`s.shownCues`）も、ここで使います。

### ⑤ チャンネルがきっかけを置いた地点

```kotlin
// A point the channel put a cue on, as for spots: not while standing still (API-CHANNEL-PACKAGE「きっかけ」).
// A spot a cue names within reach comes first (the "cued spot" rule below).
Rule("point", setOf(WalkGate.MOVING, WalkGate.SETTLED)) { s -> s.pointCue?.takeIf { cuedNear(s) == null }?.let(TalkDecision::PointCue) },
```

スポット（地図のデータにある場所）だけでなく、チャンネルは緯度・経度と半径で「この地点に来たら」というきっかけも置けます。ゲートは ④ と同じく、立ち止まっていないこと・切り替えの直後でないことです。素材を持てるのは第三者のチャンネルだけなので、組み込みのチャンネルでは `pointCue` がいつも null で、ここは素通りします。

### ⑥ 少し先の予告

近くに話すことがなければ、少し先（60m より先、300m まで）にある話題になりそうなスポットを、着く前に予告します（`TalkDecision.Preview`、platform REQ-NEARBY-TALK F-10〜F-13）。今日近くで開かれる催しがあれば、そちらを先にします（`EventPreview`。催しは明日にはないが、スポットは明日もある）。スポットの案内と同じ間隔（`SPOT_GAP`）を守り、頻度が「控えめ」なら予告しません。

予告するのは、このまま進むと道がそのスポットの 100m 以内を通るものだけです（`AheadSpot.passM`、REQ-NEARBY-TALK D-26）。「少し先」は進む向きの左右 45° まで含むので、脇に離れたスポットを予告すると、着かないまま通り過ぎてしまいます。予告したスポットは、着いたら ④ の `previewed spot` で話します。チャンネルがスポットの解説を話さない設定なら、予告の文で「着いたら話します」と約束しません（`Preview.toldOnArrival`、F-12）。電車やバスに乗っている間は、降りて寄れないので予告しません（platform RIDING R-13）。

### ⑦ 日の入り（頻度に関係なく）

```kotlin
// Heads-up before dark, regardless of the talk level: it's about getting home, not chat.
Rule("sunset", safety = true) { s ->
    val minutesLeft = (s.sunsetAt ?: s.weather?.sunsetAt)?.let { ((it - s.now) / 60_000).toInt() }
    // Too close to be useful below the latest minute; an empty range if the settings cross.
    minutesLeft?.takeIf { !s.sunsetWarned && it in s.limits[Threshold.SUNSET_LATEST_MIN]..s.limits[Threshold.SUNSET_NOTICE_MIN] }
        ?.let(TalkDecision::Sunset)
},
```

`in 5..30` は「5 以上 30 以下」という範囲の判定です。コメントの "an empty range if the settings cross" に注目してください。設定で「何分前から」（30）より「何分前を過ぎたら知らせない」（5）を大きくしてしまうと、`35..30` のような **空の範囲** になり、何も当たりません。設定画面がこの組み合わせを保存させないのは、このためです（[Threshold.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/Threshold.kt) の `conflicts`）。

### ここから黙る時間を守る

①〜⑦ は「伝えるべきこと」と、その場所でしか話せないことでした。ここから下は「言ってもいいこと」なので、ルールに `CHAT_GAP` のゲートが付いています。話し終わってから一定の時間（ふつうなら 30 秒）がたつまでは、どれも聞かれません。

### ⑧ 施設、⑨ きっかけのスポット、⑩ 休憩、⑪ 区切り、⑫ 雑談

- **⑧ 施設**: `FacilityAdvisor.pick` に任せる（[1-1](../01-kotlin-android/01-kotlin-syntax.md) のハンズオンで読んだ部品）。切り替えの直後でも案内します（安全に関わるため、`safety = true`）。乗り物の中では出しません（`ON_FOOT`）。方向は `maybeTalk` が [3-3](03-location-sensors.md) の `relativeDirection` で付けます
- **⑨ きっかけのスポット**: チャンネルがきっかけを置いたスポットに来たら、その素材を出す（`TalkDecision.SpotCue`）。チャンネルがわざわざ置いたものなので、ふだんは飛ばす種類のスポットでも、スポットの話をしないチャンネルでも出します。スポットの案内どうしの間隔（`SPOT_GAP`）には縛られず、話し終わってからの黙る時間だけを守ります。黙る時間のうちに少し通り過ぎても、5 分・200m のうちなら出します（`CUE_KEEP_MS`・`CUE_KEEP_RADIUS_M`）
- **切り替えの直後 1 分は、⑨〜⑫ を聞かない**（`SETTLED`）: 新しいチャンネルのあいさつの直後に雑談が続くと、あいさつがかすむため
- **⑩ 休憩**: 4 分とどまったら（[3-3](03-location-sensors.md) の錨の仕組み）、1 回だけ。乗り物の中では出しません（`ON_FOOT`）
- **⑪ 区切り**: 前の区切りから一定の距離を歩いたか、一定の時間がたったら。区切りでは、記録も途中まで保存します（`saveProgress`）。区切りで話さないチャンネルや乗り物の中でも、`TalkDecision.Checkpoint` を返して保存だけはします。コメント: "Still a checkpoint for the history on a quiet channel or on a ride, so the walk isn't lost if the service dies"（Service が止められても、静かな散歩の記録が失われないように）
- **⑫ 雑談**: ほかに話すことがなければ、雑談か季節の歌（下の「語りの合間」）。頻度が「控えめ」なら話しません

## 話しすぎを防ぐしくみ

`maybeTalk` は 3 秒ごとと、位置が変わるたびに呼ばれます。話しすぎないように、何重もの仕組みがあります。

| 仕組み | 場所 | 防ぐもの |
|---|---|---|
| 話している最中は判断しない | `maybeTalk` の `if (app.speaker.isSpeaking) return` | 話の途中に次の話が割り込む |
| 1 度に 1 つだけ | `talk { … }` の `tryLock`（[3-1](01-coroutines.md)） | AI が文を作っている間に、別の話が始まる |
| 最初に当たった 1 つだけ | `TalkEngine.decide` が最初の答えを返す | 1 回の判断で何個も話す |
| 同じものは 1 回だけ | `alreadyThisWalk`・`mentionedFacilities`・`sunsetWarned`・`restRemarked` | 同じスポットや施設を何度も |
| 種類ごとの間隔 | `weatherWarnedAt`・`SPOT_GAP`・`facilityMentionAt` | 同じ種類の話が続く |
| 全体の間隔 | `CHAT_GAP`（`WalkSession.silentMs` と `level.silenceMs`） | 雑談が続く |
| オンエアの間は合間のものを出さない | `onAir()`（読み上げ・季節の歌・スタジオの音声） | 歌や音声の途中に、素材や雑談が割り込む |
| 季節の歌は最後まで流す | `maybeTalk` の `if (app.songPlayer.isPlaying && decision !is TalkDecision.WeatherTurn) return` | スポットの解説などで歌が途中で切れる（天気の急変だけは歌を待たない、F-25） |

### 語りの合間: チャンネルの素材が先、なければ雑談

話すことがないとき（`TalkDecision.Nothing`）と、雑談の番が来たとき（`TalkDecision.Chat`）は、すぐ雑談にせず、まずチャンネルの **語りの合間のきっかけ**（`tick`）を試します（`WalkService.tickCues`、platform [API-CHANNEL-PACKAGE「語りの合間のきっかけ」](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/API-CHANNEL-PACKAGE.md)）。

1. オンエアが空いてから `level.silenceMs` が過ぎているか（きっかけに `gapMin` があれば、前の発言からそれも）
2. チャンネルの `tick` のきっかけを上から試し、最初に出せたものを出す（書いていないチャンネルは、省略形でスタジオ・一言）
3. どれも出せなければ、雑談か季節の歌

人の用意した素材を、AI の雑談より先に聞かせるためです（REQ-NEARBY-TALK D-10）。何も出せなかったきっかけも数えておきます（`cueFinder.record`）。数えないと、3 秒ごとに同じきっかけを試し直し、AI を呼び続けてしまうからです。

雑談は、立ち止まっているときも出ます（休憩の声かけが先に 1 回出ます。D-20）。

雑談の番では、AI にその場で頼む前に、取り置いたものを先に話します（REQ-NEARBY-TALK D-22・D-23）。

- **まとめて作った雑談**: ふつうの話題の雑談は、1 回の呼び出しで話題 3 つを、それぞれ 2〜3 段の **ひと続きの話** として作らせます（「1-1：」「1-2：」「2-1：」…）。話題の 1 段目を雑談の番に話し、残りの段は、読み上げが終わってから 5 秒の短い間で続けます。最後の話題を話している間に、次の 3 つを頼みます。まだ話していない話題は、10 分たったものや、スポット・施設などの話のあとは捨てます
- **解説の続き**: スポットの解説を頼むとき、本文のあとに「続き：」で始まる余談を 1〜3 つ一緒に書かせ、本文のあと同じく 5 秒の間で続けます（スポットから 300 m 以内のときだけ）

話題と話題の間には「黙る時間」を取り、同じ話題の段の間は短くします。1 つの話題が 1 つの話として聞こえ、AI を呼ぶ回数は増えません（platform TALK-QUALITY 第 3 部）。

答えを目印で分けるのは、プラットフォームの `TalkLines`（kit-companion）です。目印どおりでない答えは、全体を 1 つとして扱います。まとめて作った雑談と、前もって作るスポットの解説は、話す前に **確かめる AI** が読み、渡した情報にない事実の言い切りや、状況（夜なのに「夕暮れ」など）と食い違う文を挙げ、作った AI が作り直します（[4-3](../04-outside/03-ai.md)）。

### 雑談の話題: ChatTopic

雑談が毎回天気の話にならないよう、話題はアプリが順番に選びます（[ChatTopic.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-companion/src/main/kotlin/io/github/duwenji/yorisoi/kit/companion/ChatTopic.kt)、platform REQ-NEARBY-TALK F-15）。

| 話題 | 作り方 |
|---|---|
| 季節と天気・時間帯・歩いてきた道と距離・周りの見どころ・地名と土地の話・体のこと・このチャンネルらしい話題 | まとめて 3 つ（それぞれ 2〜3 段）作って取り置く（`KEPT`） |
| 調べた話 | 準備役が作った話の筋を 1 段ずつ（[4-6](../04-outside/06-agent.md)）。使える筋があれば、暦の番より先に出す |
| 暦 | その日の暦の事実を 1 つ選んで、その場で頼む |
| 近くの催し | 運営のタイルから取った、今日近くで開かれる催し（[8-10](../08-aws/10-spot-tiles.md)） |
| 季節の歌 | 前置きを一言話してから、運営が配る季節の歌を流す。歌は最後まで流すので、歌の長さのうちに通りそうなまだ話していないスポットがあれば流さない（`SongBlock.SPOT_SOON`、F-23。止まっているときは、走り出した場合も見込む） |

`enum` の並びが、そのまま順番になっています。直近 2 つと同じ話題は選ばず（`NOT_AGAIN`）、体のことは歩き始めて 30 分たってから（`BODY_AFTER_MS`）にします。

ただし、順番どおりに回すと、話の材料のない天気や時間帯の話が多くなります。そこで、**材料のある話題を先に** 選びます（platform REQ-RICH-TALK F-17）。

- 調べた話・暦・地名と土地の話（`RICH`）は、使えるものがあれば、順番より先に選ぶ
- 季節と天気・時間帯（`CAPPED`）は、それぞれ 20 分に 1 回まで（`CAPPED_GAP_MS`）
- 周りの見どころは、参考の文章の「一言」があるスポットがあるときだけ選ぶ。名前を並べるだけの話にしないため

**地名と土地の話** は、いま歩いているあたりの町・川・街道の由来や歴史です。運営のタイルの参考の文章（[8-10](../08-aws/10-spot-tiles.md)）には、町・川・街道の文（`areas`）と、その位置（町は代表点、川と街道は約 200 m ごとの点）が入っています。タイルは 5 km 四方ほどあるので、同じタイルの町を全部話すと、いる場所から遠い町の話になります。アプリは kit-geo の `SpotReferences.near()` で、町は 1 km・川と街道は 300 m 以内のものだけを近い順に取り、まだ話していないものを 1 つ選びます。同じ川がタイルに別々の線で入っていることがあるので、種類と名前で 1 つにまとめます。チャンネルの素材集に、その町・川・街道を題材にした素材（`about` の `area`）があれば、それを先に選び、運営が審査した「資料」として参考の文章より前に渡します（kit-channel の `AreaGrounding`）。話した文は端末に残し（`AreaTalks`）、次の散歩で同じ町を選んだら、前の文を渡して別の切り口で話させます。立ち止まっている間は、取り置きの地名と土地の話を先に話します（`STOPPED_FIRST`）。

### 暦は計算する: kit-calendar

「今日は小雪（しょうせつ）」「明日は十三夜」のような暦の事実は、AI に聞かずに **アプリが計算します**（platform REQ-KOYOMI）。AI に聞くと、節気の日付や旧暦を 1 日ずらして答えることがあるからです。

platform の [kit-calendar](https://github.com/duwenji/yorisoi-platform/blob/main/kit-calendar/README.md) の `Koyomi` が、日付からその日の事実の一覧を返します。

```kotlin
val koyomi = Koyomi()
val facts = koyomi.on(LocalDate.now(ZoneOffset.ofHours(9)))
```

二十四節気と月の満ち欠けは、太陽と月の位置から天文計算（Astronomy Engine）で求め、旧暦・六曜・雑節（土用・入梅など）はそこから導きます。祝日・五節句・記念日・地域の行事は表から引きます。テストでは、国立天文台の暦要項と 2016〜2027 年の日付を照らしています。

kit-walk の `CalendarChoice` が、チャンネルの好み（`calendar.prefer`・`calendar.skip`、[5-2](../05-station-format/02-package-format.md)）に合わせて 1 つを選び、雑談のプロンプトに **事実として** 渡します。AI がするのは話し方だけで、日付は作りません。暦の事実がない日は、暦の雑談を頼みません。


### 話しかけの頻度: TalkLevel

間隔の長さは、チャンネルの「話しかけの頻度」で決まります。黙る時間（`silenceMs`）は、話し始めからではなく、話し終わってから数えます。話し始めから数えると、長い解説のあとと短い雑談のあとで、黙っている時間が 1 分近く違ってしまうからです。話し終わりは、`WalkSession.noteAir` が 3 秒ごとの判定でオンエアが空いたのに気づいた時刻です（[TalkLevel.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/TalkLevel.kt)）。

```kotlin
enum class TalkLevel(
    private val words: Words,     // 画面に出す名前（4 つの言語）
    val spotGapMs: Long,          // スポットの案内どうしの間隔
    val silenceMs: Long,          // 話し終わってから黙る時間
    val milestoneDistanceM: Double,
    val milestoneIntervalMs: Long,
    val remarkOnRest: Boolean,    // 休憩の一言をするか
) {
    QUIET(Words("控えめ", "Quiet", "少说", "조용히"), 5 * MINUTE, 4 * MINUTE, 2000.0, 30 * MINUTE, remarkOnRest = false),
    NORMAL(Words("ふつう", "Normal", "普通", "보통"), 2 * MINUTE, 30 * SECOND, 1000.0, 15 * MINUTE, remarkOnRest = true),
    CHATTY(Words("おしゃべり", "Chatty", "多说", "수다스럽게"), 1 * MINUTE, 15 * SECOND, 500.0, 8 * MINUTE, remarkOnRest = true),
}
```

1-1 で見た「値ごとに項目を持てる enum」の例です。`TalkSituation.isOpen` は `level.spotGapMs` のように読むだけで、「控えめ」かどうかを `if` で分けていません。頻度の段階を足したいときは、ここに 1 行足すだけです。

### 何について話すか: チャンネル

`TalkEventKind.REST in s.events` のように、チャンネルごとに「どの場面で話すか」も決まっています。「しずかに」チャンネルなら、スポットや休憩の一言を話さない、といった具合です。第三者のチャンネル（第 6 部）も、パッケージの中でこれを決められます。

## 判断を小さな部品に分ける

`maybeTalk` 自身は、いわば **交通整理** です。判断は、Android に依存しない部品に任せています（[2-3](../02-compose/03-manual-di.md)）。

| 部品 | 判断すること | テスト |
|---|---|---|
| `TalkDecider.decide` | 今の場面で、何を話すか（ルールの順番とゲート） | `TalkDeciderTest`（52 件、場面ごと） |
| `TalkEngine`（`kit-companion`） | ルールを上から聞き、最初の答えを返す仕組み | `TalkEngineTest`（5 件） |
| `WeatherChangeDetector.detect`（`kit-geo`） | 近いうちに天気が崩れるか、何分後か | `WeatherChangeDetectorTest`（8 件） |
| `SpotChooser.pick` | 候補のうち、どのスポットを話すか | `SpotChooserTest`（9 件） |
| `FacilityAdvisor.pick` | どの施設を、どの理由で案内するか | `FacilityAdvisorTest`（8 件） |
| `WalkSession` | 距離、休憩の時間、チャンネルの切り替え | `WalkSessionStationTest`（6 件） |

`maybeTalk` は Service の中にあり、位置・天気・AI・音声・通知に囲まれているので、テストが難しい場所です。だから判断のほうを外に出し、`maybeTalk` には「様子を集めて、決めてもらい、実行する」ことだけを残しています。判断の順番が `TalkDecider` にあるので、「雷雨と日の入りが重なったら雷雨が先」のような **順番の決まり** まで、テストで守れます。

### WeatherChangeDetector を読む

天気の判定は、CycleGuide（自転車）でも使うので、platform の `kit-geo` にあります（[WeatherChange.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/weather/WeatherChange.kt)）。

```kotlin
/** A turn for the worse, most serious first. Each kind also covers the ones after it. */
enum class WeatherChangeKind {
    THUNDER,
    HEAVY_RAIN,
    /** Rain, drizzle or snow starting. */
    RAIN;
    // …
}

object WeatherChangeDetector {
    fun detect(
        weather: Weather,
        now: Long,
        lookaheadMs: Long = LOOKAHEAD_MS,
        heavyMmPerHour: Int = HEAVY_RAIN_MM_PER_H,
    ): WeatherChange? {
        // …
        // Slots not over yet whose weather starts within the lookahead.
        val coming = weather.forecast.filter { it.at > now && it.at - SLOT_MS <= now + lookaheadMs }
        for (kind in WeatherChangeKind.entries) {
            if (isHappening(kind, weather, heavyMm)) continue
            val slot = coming.firstOrNull { kind.matches(it.code, it.precipitationMm, heavyMm) } ?: continue
            // …
            return WeatherChange(kind, minutes, WeatherCodes.describe(slot.code))
        }
        return null
    }
}
```

どこまで先を見るか（`lookaheadMs`）と、どれだけ降れば強い雨か（`heavyMmPerHour`）は、使う側が渡します。散策ガイドは、設定のしきい値から渡す小さな関数を kit-walk の側に持っています（kit-walk の [WeatherChange.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/companion/WeatherChange.kt)）。`TalkDecider` が呼んでいる `WeatherChangeDetector.detect(it, s.now, s.limits)` は、この拡張関数です。

```kotlin
/** A change for the worse coming soon, as the settings set the lookahead and heavy rain (platform kit-geo). */
fun WeatherChangeDetector.detect(weather: Weather, now: Long, limits: Thresholds): WeatherChange? =
    detect(weather, now, limits.ms(Threshold.WEATHER_LOOKAHEAD_MIN), limits[Threshold.HEAVY_RAIN_MM_PER_H])
```

- 予報（15 分ごと）のうち、まだ終わっていなくて、設定の時間（既定 60 分）以内に始まるものを集める
- **深刻な順に**（雷雨 → 強い雨 → 雨）調べる。もうその天気になっているなら飛ばす（すでに降っているのに「降りそうです」とは言わない）
- 最初に見つかった種類を返す

ここでも「上から順に、最初の 1 つ」です。そして、その「上から」は **enum の並び順** で決まっています。`WeatherChangeKind.entries` は、enum を書いた順（雷雨・強い雨・雨）に並んだ一覧だからです。

### enum の並び順に意味を持たせる

並び順は、`maybeTalk` が警告を実行するところでも使われています。

```kotlin
// A thunderstorm warning also covers the rain that comes with it.
WeatherChangeKind.entries.filter { it >= change.kind }.forEach { s.weatherWarnedAt[it] = now }
```

enum の値は、書いた順に大小を比べられます（`THUNDER < HEAVY_RAIN < RAIN`）。雷雨を予告したら、`>= THUNDER`（雷雨・強い雨・雨の全部）に「予告済み」の印を付けます。雷雨の予告は雨の予告も兼ねる、という決まりを、この 1 行で表しています。

便利ですが、**並びを入れ替えると意味が変わってしまう** という危うさもあります。enum の上のコメント "most serious first. Each kind also covers the ones after it." は、その約束を書き残したものです。ハンズオンで、並びを入れ替えるとどうなるか見てみましょう。

## ハンズオン: 優先順位を壊す

天気の判定は platform の `kit-geo`、話す判断は `kit-walk` にあります。`kit-geo` を壊して、両方のテストで気づけるかを見ます。

### 1. 天気の判定のテストを流す

```sh
cd ../yorisoi-platform
./gradlew :kit-geo:testDebugUnitTest --tests '*WeatherChangeDetectorTest*'
```

8 件のテストが通ります。テストの名前を [WeatherChangeDetectorTest.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/test/java/io/github/duwenji/yorisoi/kit/geo/weather/WeatherChangeDetectorTest.kt) で見てみてください。

- steady weather is no news（天気が変わらなければ、知らせない）
- rain starting within the hour（1 時間以内に雨が降り出す）
- thunder beats rain, and is news even when it is already raining（雷雨は雨より優先。すでに雨が降っていても知らせる）
- …

### 2. enum の並びを入れ替える

platform の [WeatherChange.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/weather/WeatherChange.kt) の `WeatherChangeKind` を、深刻でない順に並べ替えます。

```kotlin
enum class WeatherChangeKind {
    /** Rain, drizzle or snow starting. */
    RAIN,
    HEAVY_RAIN,
    THUNDER;
    // …（下の matches はそのまま）
}
```

もう一度テストを流します。

```
WeatherChangeDetectorTest > thunder beats rain, and is news even when it is already raining FAILED
8 tests completed, 1 failed
```

### 3. 散歩の場面のテストでも確かめる

`kit-walk` の散歩の場面のテストを流します。`kit-walk` は同じ platform の中で `kit-geo` を使っているので、壊した `kit-geo` のソースでビルドされます。

```sh
./gradlew :kit-walk:testDebugUnitTest --tests '*TalkDeciderTest*'
```

```
52 tests completed, 3 failed
```

落ちるのは次の 3 件です。

| テスト | 出るエラー |
|---|---|
| a coming thunderstorm comes first, whatever else is due | `expected:<THUNDER> but was:<RAIN>` |
| planned spots do not outrank weather or channel cues and remain subject to skips | `expected:<THUNDER> but was:<RAIN>` |
| the same warning waits out its repeat gap | 何も話さないはずが、雨の警告を返す |

雨と雷雨の両方が予報されているとき、雨を先に見つけて返してしまうからです。「雷が来ます、建物に入ってください」と言うべきところで「雨が降りそうです」と言ってしまう、安全に関わる不具合です。判断を `TalkDecider` に移して場面のテストを書いたので、1 つの部品のテストだけでなく、「散歩の場面として何を話すか」のテストでも気づけるようになっています。部品を別のモジュールに分けても、使う側の場面のテストが、分けた先の変更を見張っています。

ただし、`maybeTalk` が警告を実行するときの `it >= change.kind` の意味も逆になります（雨の予告が、雷雨の予告を兼ねてしまう）。こちらは `maybeTalk` の中なので、テストでは見つかりません。enum の並びに意味を持たせるなら、その約束をコメントに書き、テストで守る必要があります。

### 4. 元に戻す

```sh
git checkout -- kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/weather/WeatherChange.kt
git status
```

### 5. 考えてみる

`TalkDecider.rules` で、⑦日の入りのルールを①天気の急変より上に移したら、どんな場面で困るでしょうか。

<details>
<summary>考え方の例</summary>

日の入りの 30 分前と、雷雨が 20 分後に来る予報が重なったとき、先に日の入りの一言を話し、雷雨の警告がそのあとになります。日の入りの一言を話している間（と、次の判断まで）、雷雨の警告が遅れます。安全に関わる知らせほど上に置く、というのが今の並びの考え方です。

</details>

## つまずきやすいところ

- **優先順位は一覧の並びで表す**: 条件をばらばらの場所に書くと、どれが先に判断されるのか分からなくなります
- **「伝えるべきこと」と「言ってもいいこと」を分ける**: 安全に関わる知らせは、頻度の設定や間隔に関係なく話します
- **enum の並び順に頼るなら、約束をコメントとテストに残す**: 並べ替えただけで意味が変わります
- **判断のロジックを Service に書き込まない**: 様子をただの値に集め、判断は純粋な部品（`TalkDecider`）に出します。場面ごとにテストできます

## 確認問題

<details>
<summary>問 1. 「控えめ」のチャンネルで、雷雨が近づきました。前の発言から 1 分しかたっていません。警告は話されますか。</summary>

話されます。天気の急変は `TalkDecider.rules` のいちばん上にあり、ゲートがない（頻度の設定 `level.silenceMs` による `CHAT_GAP` に関係しない）からです。ただし、ほかの話をしている最中なら、話し終わってからの判断になります。

</details>

<details>
<summary>問 2. 雷雨を予告した 20 分後、雨が降り出しそうな予報になりました。雨の予告は話されますか。</summary>

話されません（既定の設定なら）。雷雨を予告したときに、`WeatherChangeKind.entries.filter { it >= change.kind }` で雷雨・強い雨・雨の全部に「予告済み」の印を付けているので、雨も同じ種類の間隔（既定 60 分）の中にあるとみなされます。

</details>

<details>
<summary>問 3. 寺の境内で立ち止まっています。周りに 60m 以内のスポットがまだ 3 つあります。次々に案内されますか。</summary>

されません。2 分以上とどまっていると `MOVING` のゲートが閉じ、スポットのルールが聞かれないからです。代わりに、4 分たてば休憩の一言の出番になります（休憩の一言を話すチャンネルなら）。歩き出せば、間隔をあけて残りのスポットも案内されます。

</details>

---

前: [3-3 位置情報とセンサー](03-location-sensors.md) ／ 次: [4-1 HTTP と JSON](../04-outside/01-http-json.md)
