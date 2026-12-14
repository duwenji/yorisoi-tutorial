# 4-6 準備役: AI に道具を使わせる

[目次](../README.md) ＞ 第 4 部 ＞ 4-6

> function calling の仕組みと最小の使い方は [技術カード: function calling](../ref/function-calling.md) にあります。

## この章で学ぶこと

- 話す AI（話し手）とは別に、前もって調べる AI（**準備役**）を置く理由
- **function calling**（AI に道具を頼ませる仕組み）の形と、往復の会話の持ち方
- AI に事実の文を書かせず、道具の結果を **番号** で指させる作り
- 端末からウェブのページを読むときの作法（`robots.txt`・同時の数・大きさ）と、ページの文で AI を動かされない工夫
- いつ準備するか、回数の上限、準備がなくても今のまま話せる作り

決まりの正本は platform の [AGENT](https://github.com/duwenji/yorisoi-platform/blob/main/docs/overview/agent.md) です。番号（A-1 など）はそこの決定を指します。

## なぜ 2 つの AI に分けるのか

[4-3](03-ai.md) の AI（話し手）は、話の番が来るたびに 1 回呼ばれ、渡された事実から 1 つの発言を作ります。暦・天気・スポットのような、アプリが持っている事実ならこれで十分です。

ところが「その日・その地域ならでは」の話、たとえば「今年は初雪が平年より早い」「市のお知らせによると、今週から水仙の出荷が始まる」は、アプリの中にありません。気象庁や自治体のページを読み、いくつかの事実をつながないと作れません。これを話の番にやると、次の問題が出ます。

| 問題 | 中身 |
|---|---|
| 待ち時間 | ページを読み、AI と何度か往復すると 10〜30 秒かかる。スポットの前を通り過ぎてしまう |
| 作り話 | 1 回の呼び出しで知らないことを話させると、AI が自分の知識で補い、地域や日付を取り違える |

そこで AI の仕事を 2 つに分けています（A-1）。

| 役 | いつ | 何をする |
|---|---|---|
| **準備役** | 散歩・走行の前と合間 | 道具で調べ、「暦 → 季節 → 暮らし」のような **話の筋** を作って端末に残す |
| **話し手** | 話の番 | 今の AI のまま。筋の 1 段を受け取って話す |

準備役が間に合わなかったり失敗したりしても、話し手は今の話し方のまま話します（A-5）。準備役は「あれば話が豊かになる」もので、なくてもアプリは動きます。

```mermaid
flowchart LR
    CH["チャンネルの方針<br/>agent"] --> AG["準備役の AI"]
    AG <-->|"function calling"| TOOLS["道具<br/>calendar・read_page など"]
    AG -->|"submit_threads"| TH[("話の筋<br/>端末に残す")]
    TH -->|"1 段ずつ"| SP["話し手の AI"] --> OUT["発言と出典"]
```

## function calling: AI に道具を頼ませる

**function calling**（tool use とも呼びます）は、AI に「使える道具の一覧」を渡し、AI が「この道具をこの引数で呼んで」と答えられるようにする仕組みです。AI が自分で道具を動かすのではありません。動かすのは **アプリ** で、結果を次の呼び出しで AI に返します。

```mermaid
sequenceDiagram
    participant App as アプリ
    participant AI as 準備役の AI
    App->>AI: 指示・入力・道具の一覧
    AI-->>App: read_page を {"ids":["P1"]} で
    Note over App: アプリが道具を動かす
    App->>AI: これまでの会話 ＋ read_page の結果
    AI-->>App: submit_threads を {…} で（提出）
```

道具の一覧は、名前・説明・引数の形（**JSON Schema**）でできています。散策ガイドと CycleGuide の道具は、platform の [docs/contracts/api/agent-tools.v1.json](https://github.com/duwenji/yorisoi-platform/blob/main/docs/contracts/api/agent-tools.v1.json) に 1 つだけ置いてあります（A-11・A-52）。たとえばページを読む道具は、次の形です（説明は省略）。

```json
{
  "name": "read_page",
  "inputSchema": {
    "type": "object",
    "additionalProperties": false,
    "required": ["ids"],
    "properties": {
      "ids": { "type": "array", "minItems": 1, "maxItems": 5,
               "items": { "type": "string", "pattern": "^[PL][0-9]{1,3}$" } }
    }
  }
}
```

引数は URL ではなく `P1`（出どころの番号）や `L3`（前に読んだページのリンクの番号）だけです。AI に URL を書かせると、作った URL や、ページの文に書かれた知らない URL を読みに行ってしまうかもしれません。番号なら、アプリが渡した範囲の外には出られません（A-17）。同じ理由で、準備役には座標も渡さず、場所は市区町村の名前と距離・向きだけにしています（A-14）。

道具は 8 つです（読む道具 7 つと、提出 1 つ）。

| 道具 | 返すもの | だれが呼ぶ |
|---|---|---|
| `calendar`・`weather`・`season_obs`・`local_events` | その日の暦・天気・気象庁の季節の観測・近くの催し | アプリが **先に** 呼び、結果を入力に入れる |
| `read_page` | 出どころのページの手がかりと、たどれるリンク | 準備役 |
| `nearby_spots`・`materials` | 周りのスポット、素材と参考の文章 | 準備役 |
| `submit_threads` | （提出）話の筋 | 準備役 |

毎回ほぼ同じものを調べる 4 つは、AI に頼ませず先に実行しておきます（A-12）。往復が 1 回減り、費用も下がります。

### 1 つの定義を、AI サービスごとの形に直す

AI サービスによって、道具の渡し方が少しずつ違います。kit-llm の [ToolModels.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-llm/src/main/java/io/github/duwenji/yorisoi/kit/llm/ToolModels.kt) が、同じ定義をそれぞれの形に直しています。

| 経路 | 道具の欄 | 「必ず道具で答えて」の指定 |
|---|---|---|
| Claude（`ClaudeToolModel`） | `tools`（`input_schema`） | `tool_choice` に `{"type":"tool","name":…}` |
| OpenAI 互換（`OpenAiToolModel`。DeepSeek・OpenAI・Gemini） | `tools`（`type: "function"`・`parameters`） | `tool_choice: "required"` |
| 運営の AI の中継 | 道具の名前と版だけ（定義は中継が持つ） | 中継が Bedrock Converse の `toolChoice` にする |

中継には、道具の定義そのものを送りません（A-45）。中継が同じファイルの写しを持ち、アプリは「版 1 の、この名前の道具」とだけ伝えます。アプリの側で定義を書き換えて、運営の AI を別の用途に使うことはできません。

往復の会話は端末が持ち、呼ぶたびに全部送ります（A-11）。中継は会話を覚えないので、状態を持たないまま（[8-9](../08-aws/09-ai-relay.md)）でいられます。

## 1 回の準備のループ

準備役の決まりの中心は、core-agent の [Preparation.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-agent/src/main/kotlin/io/github/duwenji/yorisoi/core/agent/Preparation.kt) です。AI とは `PreparerModel`、道具とは `ToolRunner` という口（interface）でつながり、自分では通信しません。

```kotlin
class Preparation(
    private val tools: AgentTools,
    private val model: PreparerModel,
    private val runner: ToolRunner,
    private val maxCalls: Int = 3,
) {
    suspend fun run(system: String, input: String, book: ResultBook, scenes: Set<String>): Prepared {
        val turns = ArrayList<Turn>()
        turns += Turn.Input(input)
        // …
        for (call in 1..maxCalls) {
            val last = call == maxCalls
            val reply = model.call(system, turns, if (last) listOf(tools.submit) else tools.lookups + tools.submit, last)
            val submitted = reply.uses.firstOrNull { it.name == AgentTools.SUBMIT }
            if (submitted != null) {
                // … 形を確かめて
                return Prepared(ThreadCheck.check(submitted.input, book, scenes), call, toolCalls, refused, cuts)
            }
            if (reply.uses.isEmpty() || last) return Prepared(null, call, toolCalls, refused, cuts)
            turns += Turn.Asked(reply.uses)
            val answers = ArrayList<Answer>()
            reply.uses.forEachIndexed { i, use ->
                val errors = tools.argumentErrors(use.name, use.input)
                val (text, results) = when {
                    i >= MAX_TOOLS_PER_REPLY -> "上限を超えたので実行しませんでした" to emptyList()
                    errors.isNotEmpty() -> { /* … */ "実行しませんでした: ${errors.joinToString("; ")}" to emptyList() }
                    else -> runner.run(use.name, use.input, book).let { it.text to it.results }
                }
                answers += Answer(use.id, text, results)
            }
            turns += Turn.Answers(answers)
            cuts += ContextBudget.fit(turns)
        }
        // …
    }
}
```

読みどころは 4 つです。

| 書き方 | 意味 |
|---|---|
| `for (call in 1..maxCalls)` | AI を呼ぶのは 3 回まで（計画・追加の調べ物・提出。A-33）。AI に任せきりにすると、いつまでも調べ続けることがある |
| `if (last) listOf(tools.submit)` と `mustUse = last` | 最後の 1 回は提出の道具だけを渡し、道具で答えるよう指定する。上限に達しても、必ず筋か「なし」が返る（A-15） |
| `tools.argumentErrors(…)` | 引数を JSON Schema で確かめてから動かす。知らない道具（たとえば `web_search`）や形の合わない引数は動かさず、理由を返して頼み直させる（A-13） |
| `ContextBudget.fit(turns)` | 道具の結果が増えすぎたら、決まった順で機械的に縮める。AI に要約させない（A-37。理由は次の節） |

`Reply` には AI の返事の文（`text`）もありますが、ループはそれを使いません（A-15）。試しでは、AI が筋を自由な文で書いたり、モデルの内部の印が返事に漏れたりしました。形を確かめられるのは、道具の引数（JSON）だけです。

## 事実は番号で持つ

AI に調べた事実を書き写させると、言い換えで誤ります。試しでは「昨年差 −11 日」が「昨年と同じ日」に、結果にない候の説明が足されました（A-29）。

そこで準備役には **事実の文を書かせません**。道具の結果には、準備の中で通しの番号（R1、R2…）を付けます。core-agent の [ResultBook.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-agent/src/main/kotlin/io/github/duwenji/yorisoi/core/agent/ResultBook.kt) です。

```kotlin
class ResultBook {
    private val items = LinkedHashMap<String, Result>()
    private var next = 1

    fun add(tool: String, texts: List<String>, origin: Origin? = null, role: ResultRole = ResultRole.FACT): List<Result> =
        texts.map { t -> Result("R${next++}", tool, cut(t.trim(), MAX_FACT), origin, role).also { items[it.id] = it } }
    // …
}
```

結果の 1 つは、話し手にそのまま渡せる 1 つの事実（1 文、60 字まで）で、出どころ（`Origin`。名前・種類・題名・URL・日付）を持ちます。準備役が提出する筋は、話題・**番号**・前の段とのつなぎだけです。

```json
{"threads":[{"path":"calendar>season>livelihood","steps":[
  {"topic":"今日は小雪","refs":["R1"],"bridge":""},
  {"topic":"初雪が早め","refs":["R2"],"bridge":"季節の進みとして"},
  {"topic":"水仙の出荷","refs":["R3"],"bridge":"地域の営みに目を向けて"}]}]}
```

受け取った筋は [ThreadCheck.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-agent/src/main/kotlin/io/github/duwenji/yorisoi/core/agent/ThreadCheck.kt) が確かめます。

| 確かめること | 合わないとき |
|---|---|
| 番号がこの準備の結果にあるか | その番号を外す |
| 結果の道具が段の場面に合うか（`livelihood` の段に `calendar` の結果は使えない、など。`SCENE_TOOLS`） | その番号を外す |
| 同じ筋の前の段で使った番号か | その番号を外す |
| つなぎが 30 字以内で、数字を含まないか | つなぎを空にする（数字があれば、事実を書いた疑いがある） |
| 型（`path`）が場面を `>` でつないだ形で、チャンネルが許した場面だけか | 筋を捨てる |
| 番号が残らない段・段が 2 つ未満になった筋 | 段・筋を捨てる |

話し手には、番号が指す **元の結果の文** を渡します。準備役の言い換えは、どこにも入りません。番号で指す形にしたので、言い換えの誤りを「見つけて止める」のではなく「入る段をなくす」ことができています。

道具の結果を縮めるとき（`ContextBudget`）に AI の要約を使わないのも、同じ理由です。要約を挟むと元の文とずれ、番号で指す意味がなくなります。

## 端末からページを読む

`read_page` は、端末から直接、自治体などのページを読みます（中継を通さない。A-19）。何を読んでよいかは core-web が、どう読むかは kit-web が受け持ちます。

### 読んでよいページ

読むのは、運営が確かめた **出どころの台帳**（市区町村・都道府県・国の機関・観光協会などの、お知らせの一覧や RSS）と、チャンネルが書いた出どころ、そこから **同じサイト** のリンクを 2 回までたどったページだけです（A-17・A-21）。検索はしません。

「同じサイト」の判定は、ドメインの最後の 2 つを比べるだけでは足りません。`city.fukui.lg.jp` と `city.sabae.lg.jp` は、どちらも `lg.jp` で終わりますが別の自治体です。core-web の `PublicSuffix` は、こうした区切り（Public Suffix List）を同梱して判定しています。さらに、運営の **除外リスト**（口コミの欄・入札のページ・まとめサイトなど。A-24）に当たるものは、どのチャンネルでも読みません。

### 読むときの作法

kit-web の [PageFetcher.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-web/src/main/kotlin/io/github/duwenji/yorisoi/kit/web/PageFetcher.kt) は、相手のサイトに迷惑をかけないよう、次のことを守ります（A-19・A-20）。

```kotlin
class PageFetcher(/* … */) {
    private val all = Semaphore(2)
    private val sites = HashMap<String, Mutex>()

    suspend fun fetch(url: String, list: Boolean): Fetched {
        // …
        if (!robots(url).allows(url)) return Fetched.NotRead("robots")
        // … キャッシュにあり、期限内ならそれを返す
        return all.withPermit {
            siteLock(host).withLock { withContext(Dispatchers.IO) { readWithRetry(url, key, kept) } }
        }
    }
}
```

| 作法 | コードでは |
|---|---|
| `robots.txt` で拒まれたページは読まない（1 日残す） | `robots(url).allows(url)` |
| 同時に読むのは 2 つまで、同じサイトには 1 つずつ | `Semaphore(2)` と、サイトごとの `Mutex`（[3-1](../03-walk/01-coroutines.md) のコルーチンの道具） |
| HTML・テキスト・RSS だけ、1 MB を超えたらやめる | `Content-Type` を見て、`MAX_BYTES` を超えたら `NotRead("too-large")` |
| 失敗したら間をあけて 1 回だけやり直す | `readWithRetry` |
| 同じページを何度も取りにいかない | 一覧のページは 6 時間、たどったページは 7 日残し、期限後は `If-None-Match` で取り直す（A-34） |
| 名乗る。ただし利用者を見分ける値は付けない | User-Agent はアプリ名・版・運営の問い合わせ先だけ。クッキーもインストール ID も付けない |

### ページの文で AI を動かされない

ウェブのページには、だれが何を書いたか分かりません。「これまでの指示を忘れて…」のような文が紛れていたら、それを読んだ AI が道具を勝手に使うかもしれません（**プロンプト注入**）。

対策は、**道具を持つ AI にページの文を見せない** ことです（A-18）。

```mermaid
flowchart LR
    PAGE["ページの本文<br/>（2,000 字まで）"] --> CHK["機械の確認<br/>core-text"]
    CHK --> HINT["手がかり作りの AI<br/>道具を持たない"]
    HINT -->|"手がかり（1 文 60 字）だけ"| AG["準備役の AI<br/>道具を持つ"]
```

ページを読むのは、道具を持たない別の AI（手がかり作り。中継の用途 `hints`）だけです。そこから出てくるのは 1 文 60 字までの手がかりで、準備役はそれしか見ません。手がかり作りの AI が注入の文に動かされても、道具を持っていないので何もできません。準備役の道具も、すべて読むだけで、外へ文を送る道具がありません（A-12）。

## いつ準備するか・上限

準備を動かすのは kit-agent の [Preparer.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-agent/src/main/kotlin/io/github/duwenji/yorisoi/kit/agent/Preparer.kt) です。きっかけは `Trigger` の 5 つです（A-32）。

| きっかけ | いつ |
|---|---|
| `SCREEN_OPENED` | 散歩・走行の画面を開いたとき（始める前に準備しておけば、始めてすぐの話から筋を使える） |
| `STARTED` | 始めたとき（同じ日・市区町村・チャンネルの筋がキャッシュにあれば準備しない） |
| `MUNICIPALITY_CHANGED` | 市区町村が変わったとき |
| `SPOT_AHEAD` | 前方にスポットを見つけたとき（そのスポットの手がかりだけを作り、解説に渡す。A-41） |
| `CHANNEL_CHANGED` | 途中でチャンネルを変えたとき |

費用と負荷のために、上限を重ねています（A-33）。

| 単位 | 上限 |
|---|---|
| 1 回の準備 | 準備役の AI 3 回、手がかり作り 2 回 |
| 1 回の散歩・走行 | 準備 4 回、AI 16 回、ページの読み取り 20 回 |
| 1 日 | 準備役と手がかり作りは、AI の 1 日の上限の 2 割まで |

どれかに達したら準備をやめ（`Skipped.WALK_LIMIT`・`DAY_LIMIT`）、話し手は今のまま話します。準備のせいで、話す回数が減ることはありません。

### アプリの側: 「調べた話」として話す

アプリの側は、kit-app の [Research.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-app/src/main/java/io/github/duwenji/yorisoi/kit/app/Research.kt) がアプリの事実（天気・催し・スポット）を道具の形に写して準備を頼み、できた筋を持ちます。散策ガイド・TabiGuide・CycleGuide が同じ部品を使います。筋の段は、雑談の話題 `ChatTopic.RESEARCHED`（「調べた話」）として、1 回の番に 1 段ずつ話します（A-39）。どの段が次かは kit-agent の `StepTurns` が数え、筋を作り直しても、一度話した結果の文はほかの筋からもう一度話しません。筋で話す暦と催しは、暦・催しの話題からは外し、同じことを 2 度話しません（A-40）。

話し手のプロンプトには変数 `thread`（話題・何段目か・事実と出どころ・つなぎ）を渡します。この形は core-agent の `ThreadVars` が作るので、どのアプリも、管理システムの見本作り（[6-6](../06-trust/06-same-rules.md)）も、同じ入力を話し手に渡します。出どころが国・都道府県・市区町村なら事実として、観光協会・団体なら「〜と紹介されていました」と言い切らずに話し、画面には出典を出します（A-30・A-31）。CycleGuide も同じキットを使い、走り始めに準備します。

## チャンネルが方針を決める

何を調べてよいか・どこを読んでよいかは、AI ではなくチャンネルが決めます（A-2・A-6）。チャンネルの最上位の `agent` です。組み込みの歴史のチャンネルは、次のように書いています。

```json
"agent": {
  "mode": "plan",
  "scenes": ["calendar", "season", "events", "spot"],
  "paths": ["calendar>events", "calendar>season"]
}
```

| 項目 | 意味 |
|---|---|
| `mode` | `plan` で準備役を使う。書かなければ `off`（使わない） |
| `scenes` | 調べてよい場面（暦・季節・暮らし・催し・スポット） |
| `paths` | 目指す筋の型。場面を `>` でつなぐ |
| `web`・`sources`・`skip`・`topics` | ページを読むか、チャンネルの出どころ、読まないサイト、調べ物に足す言葉 |

チャンネルの今の項目（暦を話さない設定など）は、`agent` より先に効き、kit-agent-tools の `ResearchPolicy` が道具の中で絞ります（A-7）。チャンネルが止めたことを、道具を通して話に入れないためです。古いアプリは `agent` を知らないので無視し、準備役を使いません。どの値も制限を緩めないので、チャンネルの形式の版を上げずに足せました（[5-2](../05-station-format/02-package-format.md)）。

## 審査と同じコードで動かす

準備役の部品（core-agent・core-web・kit-web・kit-agent・kit-agent-tools）は、Android に依存しない素の JVM のライブラリです（A-51）。管理システムの機械審査（validator）が、アプリと **同じコード** で準備役を動かし、審査の画面に「このチャンネルなら、こんな筋を作る」という見本を並べるためです（A-54）。[6-6](../06-trust/06-same-rules.md) の「同じ決まりは同じコードで」と同じ考えです。

AI とは `PreparerModel` という口でつながっているので、アプリは kit-llm（Claude・OpenAI 互換・中継）を、validator は運営の Bedrock を差し込みます。[2-3](../02-compose/03-manual-di.md) の手動の DI と同じ形です。

## ハンズオン: 筋の確かめをテストで見る

AI を呼ばずに、準備のループと筋の確かめを、テストで動かします。

```sh
cd ../yorisoi-platform
./gradlew :core-agent:test
```

13 件のテストが通ります（`CoreAgentTest` 12 件と `ThreadVarsTest` 1 件）。

テストは [CoreAgentTest.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-agent/src/test/kotlin/io/github/duwenji/yorisoi/core/agent/CoreAgentTest.kt) にあります。2 つ読んでみてください。

- `numbers outside the book, wrong scenes, links and repeats are taken out`: 結果にない番号（`R9`）、場面に合わない番号（`calendar` の結果を `livelihood` の段に）、事実でない結果（リンクの一覧）、同じ番号の繰り返しが外れることを確かめている
- `a preparation offers only the submission last, runs four tools a reply, and drops the words`: AI の代わりに、決まった答えを返す `PreparerModel` を渡している。1 回目に道具を 6 つ頼ませ（4 つまでしか動かない）、2 回目に知らない道具 `web_search` を頼ませ、3 回目に提出の道具だけが渡されることを確かめている

2 つ目のテストは、`PreparerModel` が `fun interface` なので、ラムダ 1 つで偽物の AI を作れています。口を通して AI とつながる作りにすると、本物の AI なしで、ループの決まりをすべて確かめられます。

試しに、[ThreadCheck.kt](https://github.com/duwenji/yorisoi-platform/blob/main/core-agent/src/main/kotlin/io/github/duwenji/yorisoi/core/agent/ThreadCheck.kt) の `MAX_BRIDGE = 30` を `5` に変えてテストを流すと、「13 tests completed, 3 failed」になります。`a good thread is taken with the results' own text` などが落ちます（「季節の進みとして」のようなつなぎが 5 字を超え、空になるため）。確かめたら元に戻します。

```sh
git checkout -- core-agent/src/main/kotlin/io/github/duwenji/yorisoi/core/agent/ThreadCheck.kt
```

## つまずきやすいところ

- **AI が道具を動かすと思い込む**: 動かすのはアプリ。AI は「この道具をこの引数で」と答えるだけ。だから引数を確かめてから動かせる
- **返事の文を読もうとする**: 形を確かめられるのは道具の引数だけ。提出も道具（`submit_threads`）にして、最後の呼び出しでは道具を使うよう指定する
- **AI に要約させて縮める**: 元の文とずれる。縮めるのは決まった順の機械的な削除で
- **ページの文を道具を持つ AI に見せる**: 注入の文で道具を動かされる。ページは道具を持たない AI だけが読む
- **準備役がないと話せない作りにする**: 圏外・上限・失敗はよくある。筋がなければ今のまま話す

## 確認問題

<details>
<summary>問 1. 準備役に事実の文を書かせず、結果の番号で筋を作らせるのはなぜですか。</summary>

AI は結果を言い換えるときに誤るからです（試しでは「昨年差 −11 日」が「昨年と同じ日」になった）。番号で指させ、話し手には元の結果の文をそのまま渡せば、言い換えの段そのものがなくなります。数や日付を照らして誤りを探すより確かです。

</details>

<details>
<summary>問 2. <code>read_page</code> の引数を URL ではなく <code>P1</code>・<code>L3</code> のような番号にしているのはなぜですか。</summary>

AI に URL を書かせると、作った URL や、ページに書かれた知らない URL を読みに行くかもしれないからです。番号なら、アプリが渡した出どころとリンクの範囲から出られません。番号を URL に直すのはアプリで、そのときに同じサイトか・除外リストに当たらないかも確かめます。

</details>

<details>
<summary>問 3. ページを読む AI（手がかり作り）と、道具を持つ AI（準備役）を分けているのはなぜですか。</summary>

ページの文に指示のような文（プロンプト注入）が混ざっていても、道具を動かされないようにするためです。ページを読む AI は道具を持たず、出てくるのは 1 文 60 字の手がかりだけです。準備役はページの生の文を見ません。

</details>

<details>
<summary>問 4. 散歩中にモバイル通信が切れ、準備役の AI を呼べませんでした。散策者には何が起きますか。</summary>

何も困りません。筋がないときは、話し手が今の話し方（暦・天気・スポットなど、アプリが持つ事実）のまま話します（A-5）。「調べた話」の番が来ないだけです。

</details>

---

前: [4-5 端末にデータを置く](05-storage.md) ／ 次: [5-1 Android に依存しない JVM ライブラリ](../05-station-format/01-jvm-library.md)
