# 4-5 端末にデータを置く

[目次](../README.md) ＞ 第 4 部 ＞ 4-5

> Android Keystore の仕組みと最小の使い方は [技術カード: Android Keystore](../ref/android-keystore.md) にあります。

## この章で学ぶこと

- 散策ガイドが端末に保存しているものと、置き場所の選び方
- SharedPreferences（小さな設定）と、JSON のファイル（散歩の記録）
- 書き込みの途中で落ちてもファイルを壊さない工夫
- 保存したデータの形（キーや項目の名前）を約束として扱い、テストで守る工夫
- API キーを、端末の外に出ない鍵（Android Keystore）で暗号化する方法
- 消えてもよいもの（スポット検索の答え）をキャッシュのフォルダに置く作りと、開発者のための詳しい記録

## 何をどこに置くか

| 保存するもの | 置き場所 | 形 | 部品 |
|---|---|---|---|
| 設定（AI のサービス、チャンネル、雰囲気、しきい値…） | SharedPreferences `guide_settings` | 「キー=値」 | [SettingsRepository.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/SettingsRepository.kt) |
| API キー（AI、Google Maps） | 同じ SharedPreferences | **暗号化した文字列** | [KeyCipher.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-llm/src/main/java/io/github/duwenji/yorisoi/kit/llm/KeyCipher.kt) |
| 散歩の記録（最大 500 回） | `files/walk_history.json` | JSON のファイル | [HistoryStore.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/history/HistoryStore.kt) |
| 第三者のチャンネルの状態 | `files/channels/state.json` | JSON のファイル | [ChannelStore.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-channel/src/main/kotlin/io/github/duwenji/yorisoi/kit/channel/remote/ChannelStore.kt) |
| 第三者のチャンネルのパッケージ | `files/channels/pkg/{SHA-256}.zip` | ZIP のファイル | 同上 |
| 自分のキーで今日 AI を呼んだ回数 | SharedPreferences `ai_usage` | 「キー=値」 | [AiUsage.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-llm/src/main/java/io/github/duwenji/yorisoi/kit/llm/AiUsage.kt) |
| 運営の AI のインストール ID とトークン | SharedPreferences `ai_relay` | 「キー=値」 | [OperatorAi.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-llm/src/main/java/io/github/duwenji/yorisoi/kit/llm/OperatorAi.kt) |
| スポット検索の答え・運営のスポットのタイル | `cache/spots/*.json`・`cache/spots/tiles/` | 検索の答え・タイルをそのまま | [SpotCache.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/SpotCache.kt) |
| 散歩の詳しい記録（開発者モードだけ） | `files/diagnostics/{散歩の ID}.jsonl` | 1 行に 1 つの JSON | [SessionRecorder.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-companion/src/main/kotlin/io/github/duwenji/yorisoi/kit/companion/SessionRecorder.kt) |

どれも **アプリ専用の領域**（ほかのアプリからは読めない）に置いています。さらにマニフェストで `android:allowBackup="false"` とし、Android 12 からの決まり（`dataExtractionRules`）でも除いて、端末のバックアップにも機種変更の引っ越しにも含めません（[1-3](../01-kotlin-android/03-android-components.md)）。README のとおり、散歩の記録は「端末内に保存」し、外には出しません。

データベース（SQLite・Room）は使っていません。散歩の記録は最大 500 回で、全部読んでもメモリに収まり、検索も単純なので、JSON のファイル 1 つで足りるからです。

## 小さな設定: SharedPreferences

**SharedPreferences** は、「キー=値」の小さなデータを保存する Android の仕組みです。中身は XML のファイルで、アプリの起動時に読み込まれます。

[SettingsRepository.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/settings/SettingsRepository.kt):

```kotlin
class SettingsRepository(context: Context, /* … */) {
    private val prefs = context.getSharedPreferences("guide_settings", Context.MODE_PRIVATE)

    private val _settings = MutableStateFlow(load())
    val settings: StateFlow<GuideSettings> = _settings.asStateFlow()

    fun save(settings: GuideSettings) {
        prefs.edit {
            putString(KEY_AI_ROUTE, settings.aiRoute.name)
            putString(KEY_PROVIDER, settings.provider.name)
            putString(KEY_STATION, settings.stationId)
            putBoolean(KEY_MOOD, settings.moodEnabled)
            putInt(KEY_AMBIENT_VOLUME, settings.ambientVolume.coerceIn(0, 100))
            // …
        }
        _settings.value = load()
    }
}
```

- `prefs.edit { … }` の中で `put…` し、ブロックを抜けると保存される（AndroidX の便利な書き方）
- 保存したら、読み直して StateFlow に入れる。画面も `WalkService` も、この StateFlow を見ているので、すぐに新しい設定で動く（[2-2](../02-compose/02-state-viewmodel.md)）
- 読むときは、保存されていなければ既定値（`DEFAULTS`）を使う

`enum` の値は名前（`settings.provider.name` → `"CLAUDE"`）で保存し、読むときに名前で探しています。知らない名前（古い版にあった値など）なら既定値に戻ります。

### 変えた値だけを保存する

しきい値（[1-1](../01-kotlin-android/01-kotlin-syntax.md) の `Threshold`）の保存には、大事な工夫があります。

```kotlin
// Only overrides are stored, so a changed default in a later version still applies.
Threshold.entries.forEach { t ->
    val value = settings.thresholds.values[t]
    if (value == null || value == t.default || !t.isValid(value)) remove(thresholdPref(t))
    else putInt(thresholdPref(t), value)
}
```

散策者が **既定値から変えた項目だけ** を保存し、既定値のままの項目は保存しません。

なぜでしょうか。全部保存すると、アプリの次の版で既定値を見直した（たとえば「トイレの案内は歩き始めて 20 分」を 15 分にした）とき、散策者の端末には古い既定値（20 分）が保存されているので、新しい既定値が届きません。変えた項目だけを保存しておけば、触っていない項目には新しい既定値がそのまま使われます。[README](https://github.com/duwenji/yorisoi-sanpoguide/blob/main/README.md) にも同じことが書かれています。

> 既定値から変えた項目だけを保存するので、アプリの既定値が変わった場合、変えていない項目には新しい既定値が使われる。

チャンネルごとのカスタマイズ（話しかけの頻度など）も同じ考え方で、チャンネルの値と違うものだけを保存しています。

### 保存のキーは変えない

SharedPreferences のキー（`guide_settings` のファイル名、`station_{id}_{項目}` など）は、一度アプリを公開したら変えません。キーを変えると、新しい版は前の版が保存した値を見つけられず、散策者の設定が黙って初期値に戻ってしまうからです。

形を変えなければならなくなったら、新しい版の起動時に「古いキーの値を読み、新しいキーに書き、古いキーを消す」処理（移行）を入れます。古いキーがなければ何もしないように書けば、起動のたびに呼んでも安全です。散策ガイドは、これまでキーや形を変えずに来たので、そうした移行の処理はありません。

キーの名前が変わっていないことは、テスト（[StoredNamesTest.kt](https://github.com/duwenji/yorisoi-sanpoguide/blob/main/app/src/test/java/io/github/duwenji/yorisoi/sanpoguide/settings/StoredNamesTest.kt)）で確かめています。名前を変えるとテストが落ちるので、うっかり変えることがありません。

## 散歩の記録: JSON のファイル

[HistoryStore.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/history/HistoryStore.kt):

```kotlin
/**
 * The user's walking history, kept only on this device (app-private storage, no backup).
 * Walks are listed newest first.
 */
class HistoryStore(context: Context) {
    private val file = AtomicFile(File(context.filesDir, "walk_history.json"))
    private val lock = Mutex()

    private val _walks = MutableStateFlow<List<WalkRecord>>(emptyList())
    val walks: StateFlow<List<WalkRecord>> = _walks.asStateFlow()

    /** Inserts or replaces a walk (walks in progress are saved repeatedly as they grow). */
    suspend fun save(walk: WalkRecord) = lock.withLock {
        val updated = (listOf(walk) + _walks.value.filter { it.id != walk.id })
            .sortedByDescending { it.startedAt }
            .take(MAX_WALKS)
        _walks.value = updated
        withContext(Dispatchers.IO) { write(updated) }
    }
}
```

- `context.filesDir`: アプリ専用のフォルダ
- 全部の記録をメモリ（StateFlow）に持ち、保存のたびにファイル全体を書き直す
- 散歩中の記録は、区切りやスポットのたびに **同じ ID で何度も保存** される（[3-1](../03-walk/01-coroutines.md) の `saveProgress`）。だから「同じ ID のものを消してから足す」
- `Mutex` で、保存が重ならないようにする（散歩の途中の保存と、終わりの保存がほぼ同時に来ることがある）
- 書き込みは `Dispatchers.IO` で（[3-1](../03-walk/01-coroutines.md)）

### 書き込みの途中で落ちても壊さない: AtomicFile

ファイルを書いている途中で、電池が切れたり、アプリが止められたりしたらどうなるでしょう。ファイルが **半分だけ書かれた壊れた状態** になり、次に起動したとき、500 回分の散歩の記録が全部読めなくなるかもしれません。

`AtomicFile` は、これを防ぐ AndroidX の部品です。

```kotlin
private fun write(walks: List<WalkRecord>) {
    val json = JSONArray().apply { walks.forEach { put(WalkJson.toJson(it)) } }.toString()
    val out = file.startWrite()
    try {
        out.write(json.toByteArray(Charsets.UTF_8))
        file.finishWrite(out)
    } catch (e: Exception) {
        file.failWrite(out)
        Log.w(TAG, "Could not save walk history", e)
    }
}
```

1. `startWrite()`: 本物のファイルではなく、**新しいファイル** に書き始める
2. 書き終わったら `finishWrite()`: 新しいファイルを本物のファイルと **入れ替える**
3. 失敗したら `failWrite()`: 新しいファイルを捨てる。本物のファイルは前のまま

入れ替えは一瞬で終わる（途中の状態がない）ので、いつ落ちても、ファイルは「前の版」か「新しい版」のどちらかで、壊れた状態にはなりません。

[ChannelStore.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-channel/src/main/kotlin/io/github/duwenji/yorisoi/kit/channel/remote/ChannelStore.kt) も、同じことを手で書いています。

```kotlin
fun save(state: ChannelState) {
    dir.mkdirs()
    val tmp = File(dir, "state.json.tmp")
    tmp.writeText(encode(state).toString())
    if (!tmp.renameTo(stateFile)) {
        stateFile.delete()
        tmp.renameTo(stateFile)
    }
}
```

`state.json.tmp` に書いてから、名前を変えて入れ替えています。

### 読めなかったら、空から始める

```kotlin
private fun read(): List<WalkRecord> = try {
    // … ファイルを読んで JSON から WalkRecord に …
} catch (e: Exception) {
    Log.w(TAG, "Could not read walk history; starting fresh", e)
    emptyList()
}
```

それでも読めなかった場合は、アプリを落とさず、空の記録から始めます。記録が読めないことは残念ですが、アプリが起動しなくなるよりはずっとよいからです。

## 記録の形は約束

ファイルに保存した JSON の項目の名前も、SharedPreferences のキーと同じく、アプリの「約束」の一つです。

```kotlin
/** The history file's format, one walk at a time. Its field names are a promise: renaming one loses every saved walk. */
internal object WalkJson {
    fun fromJson(o: JSONObject): WalkRecord {
        val route = o.getJSONArray("route")
        val visits = o.getJSONArray("visits")
        val stations = o.getJSONArray("stations")
        return WalkRecord(
            id = o.getLong("id"),
            startedAt = o.getLong("startedAt"),
            // …
            visits = (0 until visits.length()).map {
                val v = visits.getJSONObject(it)
                SpotVisit(
                    // …
                    remark = if (v.isNull("remark")) null else v.getString("remark"),
                    lat = v.getDouble("lat"),
                    lon = v.getDouble("lon"),
                    station = v.getString("station"),
                )
            },
            // …
        )
    }
}
```

- 必ずある項目は `get…` で読む。なければ壊れたデータなので例外になり、[前の節](#読めなかったら空から始める)のとおり空から始める
- 値がないこともある項目（`remark`。AI が何も言わなかったとき）は、null を書き、`isNull` で確かめる（[4-1](01-http-json.md) の `get…` と `opt…` の使い分け）

公開したあとで項目を **足す** ときは、前の版が保存した記録にはその項目がありません。そのときは、足した項目を `opt…` や `has` で読み、なければ空や null として扱います。第 6 部の API-CHANNEL-LIST の「知らない項目は無視する。項目の追加は互換性のある変更」と同じ考え方を、端末の中のデータにも当てはめます。

テスト（[WalkJsonTest.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/test/kotlin/io/github/duwenji/yorisoi/kit/walk/history/WalkJsonTest.kt)）は、書いて読み直すと同じものに戻ることを確かめています。

```kotlin
@Test
fun `a walk survives a round trip, channels included`() {
    assertEquals(walk, WalkJson.fromJson(JSONObject(WalkJson.toJson(walk).toString())))
}
```

## 消えてもよいもの: スポット検索のキャッシュ

近くのスポットは、OpenStreetMap のデータを Overpass という公開のサーバーに聞いて探します（[4-1](01-http-json.md)）。このサーバーはよく混んでいて、`429`・`504` を返したり、何十秒も待たされたりします。ところが OpenStreetMap のデータは、ゆっくりとしか変わりません。昨日歩いた道のスポットは、今日もほとんど同じです。

そこで、検索の答えを端末に残しておき、近くで検索するときに使います（kit-geo の [SpotCache.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-geo/src/main/java/io/github/duwenji/yorisoi/kit/geo/SpotCache.kt)）。

### filesDir ではなく cacheDir に置く

```kotlin
spotCache = SpotCache(File(cacheDir, "spots"))
```

Android のアプリには、自分専用のフォルダが 2 つあります。

| フォルダ | 中身 | 消えるとき |
|---|---|---|
| `filesDir` | なくなると困るもの（散歩の記録、チャンネル） | アプリを消したとき |
| `cacheDir` | なくなっても作り直せるもの | 端末の容量が足りなくなると、Android が消すことがある。設定の「キャッシュを削除」でも消える |

検索の答えは、消えても Overpass に聞き直せば済むので `cacheDir` に置きます。そのぶん、消えていても困らないように作ります（ないときは、ふつうに検索するだけ）。

### ファイルの名前に、何の答えかを書く

```kotlin
val name = String.format(Locale.ROOT, "%d_%.5f_%.5f_%s%s", fetchedAt, lat, lon, key, SUFFIX)
val tmp = File(dir, "$name.tmp")
tmp.writeText(body)
if (!tmp.renameTo(File(dir, name))) { /* … */ }
```

- いつ（`fetchedAt`）・どこで（緯度・経度）・何を（お店の種類など）探した答えかを、**ファイルの名前** に書きます。一覧の表（インデックス）を別に持たないので、表と中身が食い違うことがありません。探すときは、名前だけを読んで、近くて新しいものを選びます
- 中身は、Overpass が返した答えを **そのまま** 書きます。読むときに同じ `parse` を通すので、読み方を 2 通り持たずに済みます
- 書くときは、まず `.tmp` に書いてから名前を変えます。[AtomicFile](#書き込みの途中で落ちても壊さない-atomicfile) と同じく、書いている途中で落ちても、中途半端なファイルが「答え」として読まれません

### 新しさで使い分ける

| 答えの古さ | どう使うか | `SpotSource` |
|---|---|---|
| 設定の日数（既定 7 日）以内 | Overpass に聞かずに、そのまま使う | `CACHE` |
| それより古い（90 日まで） | すぐ見せておき、裏で Overpass に聞き直す | `STALE` |
| Overpass が失敗した | 600m 以内の答えがあれば、それを見せる | `FALLBACK` |

運営のスポットのタイル（[8-10](../08-aws/10-spot-tiles.md)）があれば、Overpass よりも先にそれを使います（`TILES`）。取ったタイルも同じフォルダの `tiles/` に残し、次はそれを使います（`KEPT_TILES`）。

Overpass が失敗したら、すぐに聞き直さず、30 秒・1 分・2 分・5 分と間を空けます（`RETRY_DELAYS_MS`）。混んでいるサーバーに、10 秒ごとの位置のたびに聞き直すと、もっと混ませてしまうからです。

全部で 10MB を超えたら古いものから消し、90 日を過ぎたものも消します（`trim`）。消えてもよいフォルダでも、置きっぱなしにはしません。

### 残すことの重さ

検索の答えは、置いてある場所を並べると **散策者がどこを歩いたか** がおおよそ分かります。だから、

- 設定で、残すかどうか・何日まで使うかを選べ、「今すぐ消す」もある
- 記録の画面で散歩の記録を全部消すと、検索の答えも一緒に消す（`HistoryViewModel.clearAll`）

便利のために残すものも、何が分かってしまうかを考えて、消す手段を用意します。

## 開発者のための詳しい記録: SessionRecorder

散歩のあとで「なぜあのとき話しかけたのか」「AI に何を頼み、何が返ったのか」を確かめたいことがあります。開発者モードで散歩すると、kit-companion の [SessionRecorder.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-companion/src/main/kotlin/io/github/duwenji/yorisoi/kit/companion/SessionRecorder.kt) が、出来事を 1 つずつ書き残します。

```kotlin
fun event(type: String, fields: List<Pair<String, Any?>>) {
    val f = file ?: return
    val o = JSONObject().put("t", clock()).put("type", type)
    fields.forEach { (k, v) -> o.put(k, v ?: JSONObject.NULL) }
    val line = o.toString()
    writer.execute {
        try {
            f.appendText(line + "\n")
        } catch (e: IOException) {
            onWriteError(e)
        }
    }
}
```

- **1 行に 1 つの JSON**（JSON Lines、`.jsonl`）で、ファイルの最後に **足していく** だけです。散歩の記録（`walk_history.json`）のように全体を書き直さないので、出来事が多くても軽く済みます。途中で落ちて最後の行が欠けても、読むときにその行だけを飛ばします
- 書くのは、ただ 1 つのスレッド（`newSingleThreadExecutor`）です。書く順番が出来事の順番のまま保たれ、散歩の判断（メインのスレッド）はファイルを待ちません
- 残すのは最近の 30 回の散歩だけで、端末の外には送りません。開発者が記録の画面から書き出したときだけ、外に出ます（[WalkExport.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/diagnostics/WalkExport.kt)）
- 素の JVM のキットなので、CycleGuide も同じ部品で走行を記録します。どんな出来事を書くかは、アプリが決めます（`startType = "walk_start"` など）

## API キーを暗号化する: Android Keystore

AI のキーは、散策者のお金に直結する秘密です。SharedPreferences にそのまま保存すると、端末の中のファイルに平文で残ります。

散策ガイドは、キーを **暗号化してから** 保存しています。[KeyCipher.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-llm/src/main/java/io/github/duwenji/yorisoi/kit/llm/KeyCipher.kt)（キット `kit-llm`。Keystore の別名 `sanpo_api_keys` は、変えると保存したキーが読めなくなるので、変えてはいけません。コメントにもそう書いてあります）:

```kotlin
/** Encrypts API keys with an AES key that never leaves the Android Keystore. */
object KeyCipher {
    private const val KEYSTORE = "AndroidKeyStore"
    /** The Keystore entry holding the key: changing it loses every saved API key. */
    internal const val ALIAS = "sanpo_api_keys"
    private const val TRANSFORMATION = "AES/GCM/NoPadding"
    private const val IV_BYTES = 12

    fun encrypt(plain: String): String {
        val cipher = Cipher.getInstance(TRANSFORMATION).apply { init(Cipher.ENCRYPT_MODE, secretKey()) }
        val out = cipher.iv + cipher.doFinal(plain.toByteArray(Charsets.UTF_8))
        return Base64.encodeToString(out, Base64.NO_WRAP)
    }

    /** Returns null if the value can't be decrypted (e.g. the keystore entry was reset). */
    fun decrypt(encoded: String): String? = try {
        val bytes = Base64.decode(encoded, Base64.NO_WRAP)
        val cipher = Cipher.getInstance(TRANSFORMATION).apply {
            init(Cipher.DECRYPT_MODE, secretKey(), GCMParameterSpec(128, bytes, 0, IV_BYTES))
        }
        String(cipher.doFinal(bytes, IV_BYTES, bytes.size - IV_BYTES), Charsets.UTF_8)
    } catch (e: Exception) {
        null
    }

    private fun secretKey(): SecretKey {
        val keyStore = KeyStore.getInstance(KEYSTORE).apply { load(null) }
        (keyStore.getKey(ALIAS, null) as? SecretKey)?.let { return it }
        return KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, KEYSTORE).apply {
            init(
                KeyGenParameterSpec.Builder(ALIAS, KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
                    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
                    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
                    .setKeySize(256)
                    .build()
            )
        }.generateKey()
    }
}
```

### 鍵の置き場所が大事

暗号化の鍵をアプリのファイルに置いたら、鍵と暗号文が同じ場所にあることになり、意味がありません。**Android Keystore** は、鍵を **アプリから取り出せない場所**（端末によっては専用の安全なチップ）で作って保管し、暗号化・復号をその中でやってくれる仕組みです。

[第 6 部](../06-trust/04-two-tier-keys.md) の AWS KMS を思い出してください。「鍵を外に出さず、使うときは中でやってもらう」という同じ考え方です。KMS がクラウドで、Keystore が端末の中でそれをしています。

| | AWS KMS（第 6 部） | Android Keystore（この章） |
|---|---|---|
| どこにあるか | クラウド（AWS） | 端末の中 |
| 鍵 | Ed25519（署名） | AES（暗号化） |
| 何に使うか | 承認済みチャンネル・リストへの署名 | API キーの暗号化 |
| 鍵を取り出せるか | できない | できない |

### 暗号化の手順

1. **鍵を用意する**（`secretKey`）: Keystore に `sanpo_api_keys` という名前の鍵があればそれを、なければ 256 ビットの AES の鍵を Keystore の中で作る
2. **暗号化する**（`encrypt`）: AES-GCM で暗号化する。GCM は、暗号化と同時に **改ざんの検出** もしてくれる方式
3. **IV を前に付ける**: GCM は、暗号化のたびに **IV**（初期化ベクトル、12 バイトの使い捨ての乱数）を使う。復号に同じ IV が要るので、暗号文の前にくっつけて保存する（`cipher.iv + cipher.doFinal(…)`）
4. **文字にする**: バイト列を base64 にして、SharedPreferences に文字列として保存する（[技術カード: base64url と base32](../ref/base64url-base32.md)。こちらは普通の base64）

復号は、その逆です。先頭の 12 バイトを IV として取り出し、残りを復号します。

### 復号できなかったら

```kotlin
/** Returns null if the value can't be decrypted (e.g. the keystore entry was reset). */
```

端末の設定を変えたり、アプリのデータが一部だけ消えたりすると、Keystore の鍵がなくなることがあります。そのときは例外で落とさず null を返し、「キーが設定されていない」状態として扱います。散策者はキーを入れ直せば元どおり使えます。

## ハンズオン: 記録の形の約束を確かめる

### 1. テストを流す

散歩の記録の部品は platform の `kit-walk` にあるので、platform で流します。

```sh
cd /c/Dev/apps/yorisoi-platform
./gradlew :kit-walk:testDebugUnitTest --tests '*WalkJsonTest*'
```

4 件のテストが通ります。

- a walk survives a round trip, channels included（保存して読み直すと、チャンネルの記録も含めて同じものになる）
- a legacy walk without plan loads with an empty plan（散歩の計画（`plan`）を足す前に保存した記録も、計画が空の記録として読める）
- a walk keeps the frequent ways gone along（よく通る道の記録も残る）
- a walk keeps the local events talked of, with their sources（話した地域の催しと、その出どころも残る）

2 つ目は、記録の形に項目を **足した** ときのテストです。前の版のアプリで保存した記録には `plan` がありません。それでも読めることを、古い形の JSON をそのまま書いたテストで守っています。

### 2. 読む側の名前だけ変えてみる

[HistoryStore.kt](https://github.com/duwenji/yorisoi-platform/blob/main/kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/history/HistoryStore.kt) の `WalkJson.fromJson` で、

```kotlin
val stations = o.getJSONArray("stations")
```

を

```kotlin
val stations = o.getJSONArray("segments")
```

に変えて、テストを流します。

```
WalkJsonTest > a walk keeps the frequent ways gone along (platform REQ-FREQUENT-WAYS F-12) FAILED
    org.json.JSONException at WalkJsonTest.kt:33
WalkJsonTest > a walk keeps the local events talked of, with their sources (platform REQ-LOCAL-EVENTS F-32) FAILED
    org.json.JSONException at WalkJsonTest.kt:43
WalkJsonTest > a legacy walk without plan loads with an empty plan FAILED
    org.json.JSONException at WalkJsonTest.kt:54
WalkJsonTest > a walk survives a round trip, channels included FAILED
    org.json.JSONException at WalkJsonTest.kt:27
4 tests completed, 4 failed
```

どれも `JSONObject["segments"] not found.` で落ちます。書く側（`toJson`）は今までどおり `stations` と書くので、すでに保存された記録はどれも読めなくなります。もしこの変更がそのまま出荷されたら、更新した散策者は `read()` の `catch` で「読めないので空から始める」ことになり、**それまでの散歩の記録がすべて画面から消えて** しまいます。小さな変更が大きな事故につながる例です。

### 3. 元に戻す

```sh
git checkout -- kit-walk/src/main/kotlin/io/github/duwenji/yorisoi/kit/walk/history/HistoryStore.kt
git status
```

### 4. 端末の中をのぞく（任意・デバッグ版だけ）

デバッグ版をエミュレータに入れていれば、`run-as` でアプリ専用の領域をのぞけます（Android SDK の `adb` を使います。[3-2](../03-walk/02-service.md) のハンズオンを参照）。

```sh
adb shell run-as io.github.duwenji.yorisoi.sanpoguide ls files shared_prefs
```

`files/` に `walk_history.json` と `channels/`、`shared_prefs/` に `guide_settings.xml` が見えるはずです。`guide_settings.xml` の中の API キーの値が、暗号化された（読めない）文字列になっていることも確かめられます。

> `run-as` は、デバッグ版（`./gradlew installDebug` で入れたもの）でしか使えません。リリース版が入っていると `package not debuggable` と表示されます。リリース版とデバッグ版は署名が違うので、デバッグ版に入れ替えるにはアンインストールが要り、**端末の散歩の記録や設定が消えます**（[1-4](../01-kotlin-android/04-signing-apk.md)）。大事なデータがある端末では試さないでください。

## つまずきやすいところ

- **書き込みの途中で落ちる前提で書く**: `AtomicFile` や「一時ファイルに書いて名前を変える」で、ファイルを壊さない
- **保存した形は約束**: キーや項目の名前を変えない。公開したあとで足した項目は、なくても読めるように
- **既定値は保存しない**: 変えた値だけを保存すれば、次の版の既定値の見直しが届く
- **秘密は平文で保存しない**: Keystore の鍵で暗号化する。鍵そのものをファイルに置かない
- **読めなくても落とさない**: 空から始める、キーがない扱いにする

## 確認問題

<details>
<summary>問 1. 散歩の記録を書いている途中で電池が切れました。次に起動したとき、記録はどうなっていますか。</summary>

書き込みの前の記録がそのまま残っています。`AtomicFile` は新しいファイルに書いてから、書き終わったときに一瞬で入れ替えるので、途中で落ちても本物のファイルは前のままです。失われるのは、その最後の保存の分だけです。

</details>

<details>
<summary>問 2. 散策者が「トイレの案内」の距離を変えず、既定値の 100m のまま使っています。次の版で既定値を 80m にしました。散策者の端末ではどうなりますか。</summary>

80m になります。既定値のままの項目は保存していないので、新しい版の既定値がそのまま使われます。

</details>

<details>
<summary>問 3. API キーを暗号化する鍵を、アプリのファイルに保存しないのはなぜですか。</summary>

鍵と暗号文が同じ場所にあると、ファイルを読める人は鍵も読めてしまい、暗号化の意味がないからです。Android Keystore は、鍵をアプリから取り出せない場所で作って保管し、暗号化と復号をその中で行います。

</details>

---

前: [4-4 声と音](04-voice-sound.md) ／ 次: [4-6 準備役: AI に道具を使わせる](06-agent.md)
