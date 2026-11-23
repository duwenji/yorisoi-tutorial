# function calling（tool use）

[目次](../README.md) ＞ [技術カード](README.md) ＞ function calling

## 一言で

AI（大規模言語モデル）に「使える道具の一覧」を渡し、AI が「この道具を、この引数で呼んでほしい」と答えられるようにする仕組みです。Anthropic は **tool use**、OpenAI は **function calling** と呼びます。道具を実際に動かすのは AI ではなく、呼び出した側のプログラムです。

## 仕組み

```mermaid
sequenceDiagram
    participant P as プログラム
    participant AI as AI サービス
    P->>AI: 会話 ＋ 道具の一覧（名前・説明・引数の JSON Schema）
    AI-->>P: 道具の呼び出し（id・名前・引数の JSON）
    Note over P: 引数を確かめて、道具を動かす
    P->>AI: 会話 ＋ さっきの呼び出し ＋ 結果（同じ id で）
    AI-->>P: 次の呼び出し、または普通の返事
```

- **道具の定義**: 名前・説明・引数の形（**JSON Schema**）。AI は説明を読んで、いつどの道具を使うかを決めます
- **呼び出し**: AI の返事に「道具の呼び出し」が入ります。1 回の返事に複数入ることもあります。それぞれに id が付きます
- **結果を返す**: プログラムが道具を動かし、結果を呼び出しの id と組にして、次の要求の会話に足します
- **AI は会話を覚えない**: 2 回目の要求でも、1 回目の会話・呼び出し・結果を **全部** 送ります
- **道具の使い方の指定**: 「使っても使わなくてもよい」（`auto`）、「どれかを必ず使う」（Claude は `any`、OpenAI は `required`）、「この道具を必ず使う」を選べます。決まった形の答えがほしいときは、答えそのものを道具の引数にして、その道具を必ず使わせます
- **引数は信じない**: AI は Schema に合わない引数や、知らない道具の名前を返すことがあります。動かす前に確かめます

## 最小の使い方

Claude の Messages API に、天気を調べる道具を 1 つ渡す例です（`ANTHROPIC_API_KEY` が要ります）。

```sh
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-haiku-5-5",
    "max_tokens": 512,
    "tools": [{
      "name": "weather",
      "description": "市の今日の天気を返す",
      "input_schema": {
        "type": "object",
        "required": ["city"],
        "properties": { "city": { "type": "string" } }
      }
    }],
    "messages": [{ "role": "user", "content": "福井市は傘が要る？" }]
  }'
```

返事の `content` に、次のような呼び出しが入ります（`stop_reason` は `tool_use`）。

```json
{ "type": "tool_use", "id": "toolu_01…", "name": "weather", "input": { "city": "福井市" } }
```

プログラムが天気を調べたら、会話に AI の呼び出しと結果を足して、もう一度送ります。

```json
"messages": [
  { "role": "user", "content": "福井市は傘が要る？" },
  { "role": "assistant", "content": [ { "type": "tool_use", "id": "toolu_01…", "name": "weather", "input": { "city": "福井市" } } ] },
  { "role": "user", "content": [ { "type": "tool_result", "tool_use_id": "toolu_01…", "content": "雨のち曇り、降水確率 70%" } ] }
]
```

OpenAI 互換の API（DeepSeek・OpenAI・Gemini など）も考え方は同じで、形が少し違います。

| | Claude | OpenAI 互換 |
|---|---|---|
| 道具の欄 | `tools[].input_schema` | `tools[].function.parameters`（`type: "function"`） |
| AI の呼び出し | `content` の `tool_use` | `message.tool_calls`（引数は **JSON の文字列**） |
| 結果を返す | `user` の `tool_result`（`tool_use_id`） | `role: "tool"` のメッセージ（`tool_call_id`） |
| 必ず道具を使わせる | `tool_choice: {"type":"any"}` か `{"type":"tool","name":…}` | `tool_choice: "required"` |

## このリポジトリでは

- 準備役（[4-6](../04-outside/06-agent.md)）が、暦・ページ・スポットなどの道具で調べ、提出の道具 `submit_threads` で話の筋を出す
- 道具の定義は platform の `docs/contracts/api/agent-tools.v1.json` に 1 つ。kit-llm の `ClaudeToolModel`・`OpenAiToolModel` が、それぞれの形に直す
- 運営の AI の中継（[8-9](../08-aws/09-ai-relay.md)）は、Bedrock の Converse API の `toolConfig` で同じことをする。定義は中継が持ち、アプリは道具の名前と版だけを送る
- 道具を持つ AI にはウェブのページの文を見せない。ページは道具を持たない別の AI が手がかりにする（プロンプト注入の対策）

## よくある間違い

| 間違い | 起きること | 正しくは |
|---|---|---|
| AI が道具を動かすと思う | 結果を返さずに待ち続ける | 呼び出しを受けたら、プログラムが動かして結果を返す |
| 2 回目に結果だけを送る | AI は何の結果か分からない | 前の会話と AI の呼び出しも一緒に送る |
| 引数を確かめずに動かす | 作った URL を読む、範囲の外を調べる | JSON Schema で確かめ、合わなければ理由を返す |
| 引数に URL や座標を書かせる | ページの文や AI の思い込みで、知らない場所へ出る | 番号や名前だけにして、プログラムが本物に直す |
| 返事の文から答えを読み取る | 形が毎回変わり、モデルの内部の印が混ざることもある | 答えも道具の引数にして、その道具を必ず使わせる |
| 道具を持つ AI に、外から来た文（ページ・メール）をそのまま見せる | 文に紛れた指示で道具を動かされる | 外の文は道具を持たない AI か、機械の処理だけが読む |

## 版と公式ドキュメント

| 項目 | 版 |
|---|---|
| Anthropic Messages API | `anthropic-version: 2023-06-01`（kit-llm の `ClaudeToolModel`） |
| 道具の定義 | `agent-tools.v1.json` の版 1（platform） |

- [Anthropic: Tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview)
- [OpenAI: Function calling](https://platform.openai.com/docs/guides/function-calling)
- [Amazon Bedrock: Converse API の tool use](https://docs.aws.amazon.com/bedrock/latest/userguide/tool-use.html)
- [JSON Schema](https://json-schema.org/)
