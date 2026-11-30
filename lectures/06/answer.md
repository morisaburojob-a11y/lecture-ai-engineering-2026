# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- 回答モデル（実行時の`[model]`）：gemini-3.5-flash-lite
- STEP 1 のツールの名前：`glossary_search_glossary`（第5回までの`app.agent --list-tools`は`search_materials`の1個。MCP版は「サーバー名`glossary`＋`_`＋関数名`search_glossary`」になり、説明文は`app/tools.py`のdocstringそのもの、引数は`{"query": {"title": "Query", "type": "string"}}`。同じ`search_glossary`を第3回のように関数ツールとして登録して表示すると`{"query": {"type": "string"}}`で、MCP経由では`title`が付く点だけが違った）
- STEP 2 の [tool call]：
  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
  [usage] 入力 709 tokens / 出力 150 tokens / モデル応答 2 回
  ```
- STEP 3 の [tool call]：
  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
  [usage] 入力 2,224 tokens / 出力 142 tokens / モデル応答 2 回
  ```
- STEP 4 の [tool call]：
  ```text
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
  [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
  [usage] 入力 11,144 tokens / 出力 138 tokens / モデル応答 3 回
  ```
- 気づき・疑問：
  - STEP 3 では、fetch サーバーのログに`GET https://modelcontextprotocol.io/robots.txt`→`GET https://modelcontextprotocol.io/`（307 リダイレクト）→もう一度 robots.txt→`.../docs/2026-07-28/getting-started/intro.md`が出た。モデルが渡した URL は1つでも、サーバーは robots.txt の確認とリダイレクトの追跡で計4回アクセスしていた。既定の動作（robots.txt を守る）がログで確かめられた
  - `fetch_fetch`の説明文は英語で、「もともとインターネットにアクセスできず断るよう言われていたが、このツールでアクセスできるようになった」という、モデルへの指示のような文が入っていた。サーバーの作者が書いた説明文が、そのまま指示文に近い効き方をする。出所の分からないサーバーを足さない理由が具体的に分かった
  - 試行回数を増やせば fetch を呼ばない回もあるかを確かめるため、STEP 3 と同じ質問を同じ条件で繰り返した（`build_mcp_agent()`に設定ファイルを渡して`run_sync`を繰り返す小さなスクリプトで実行）

    | 設定 | fetch を呼んだ回数 | 呼ばれ方 | モデル応答 | 入力トークン |
    |---|---|---|---|---|
    | ツール2個（glossary＋fetch、STEP 3 と同じ） | 5回中5回 | 毎回`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`だけ | 毎回2回 | 毎回 2,224 |
    | ツール7個（＋aws、STEP 4 の設定） | 5回中5回 | 毎回 fetch のあとに`glossary_search_glossary({'query': 'MCP'})`も呼んだ | 毎回3回 | 毎回 10,289 |

    - 10回すべてで fetch が呼ばれ、ほとんどぶれなかった。質問に URL がそのまま入っていること、それを読めるツールが fetch しかないこと、`INSTRUCTIONS`の最後の1行、fetch の説明文の「アクセスできるようになった」が、すべて呼ぶ方向に働いたためと考えられる。ただし10回では「必ず呼ぶ」とまでは言えない。URL を書かずに「MCP の公式サイトを要約して」と聞く、指示文の最後の1行を消す、といった条件では変わるかもしれない
    - ツール7個のときは、頼んでいない用語集の検索（`MCP`）を毎回していた。指示文の「用語を答える前に必ず search_glossary で用語集を確認する」が効いたためで、そのぶんモデル応答が1回増えた。fetch を呼ぶかどうかより、ツールや指示文が増えたときに余分なツールを呼ぶかどうかの方が、設定で変わりやすい
    - MCP はモデルがもともと知っていそうな話題なので、fetch を呼ばずに記憶だけでそれらしい要約を書くこともありうる。回答の見た目では区別できないので、`--trace`で実際に取得したかを確かめる必要がある
  - STEP 4 で AWS を足すと、ツールは2個から7個（`aws_aws___read_documentation`、`aws_aws___search_documentation`、`aws_aws___list_regions`、`aws_aws___get_regional_availability`、`aws_aws___retrieve_skill`）に増えた。サーバー側のツール名がもともと`aws___`で始まるので、接頭辞を付けると`aws_aws___…`と重なって読みにくい。設定ファイルのサーバー名は短く、重ならない名前にした方がよい
  - 入力トークンは STEP 2（ツール1個）の 709 から、STEP 4（ツール7個、モデル応答3回）では 11,144 に増えた。質問も応答回数も違うので単純には比べられないが、ツールの説明文と検索結果が毎回入力に入るぶん、ツールを足すほど1回あたりのトークンが増えることは実感できた
  - STEP 4 の1回目の検索は日本語の検索語（「Amazon S3 バージョニング 概要」）で、上位が S3 のメタデータ検索のスキルだった。2回目にモデルが英語（「Using versioning in S3 buckets」）で検索し直し、目的のページにたどり着いた。ツールの結果を見て呼び直すかどうかをモデルが決めている
  - `INSTRUCTIONS`には「回の内容を聞かれたら get_lecture_summary を使う」とあるが、演習の時点ではサーバーがこのツールを公開していない。指示文とツール一覧が食い違っていても、エラーにはならない（宿題・基礎で公開すると一致する）
  - `uv run pytest -q`：21 passed

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：普段使っている **Claude Code** の MCP サーバーの設定方法を公式ドキュメントで調べ、演習の`app/mcp_servers.json`と比べた
  - 調べた日：2026-11-30
  - 参照した公式ドキュメント：https://code.claude.com/docs/en/mcp
- 結果：

  | 調べること | Claude Code | 演習の`app/mcp_servers.json` |
  |---|---|---|
  | 設定を書く場所 | 範囲（scope）によって変わる。local（既定）と user は`~/.claude.json`、project はリポジトリ直下の`.mcp.json`。手で書くほかに、`claude mcp add`／`claude mcp add-json`のコマンドで登録できる。`claude mcp list`・`get`・`remove`で管理し、セッションの中では`/mcp`で状態の確認と OAuth のログインができる | `app/mcp_servers.json`の1か所だけ。ファイルを手で書き換える。登録用のコマンドはない |
  | コマンドで起動する書き方 | `claude mcp add --transport stdio <名前> -- <コマンド> [引数...]`。`--`の後ろがそのままサーバーのコマンドになる。環境変数は`--env KEY=value`。JSON では`"command"`・`"args"`・`"env"`で、演習と同じ形（`"type": "stdio"`も書ける） | `"command"`・`"args"`（`"env"`も読む）。`"type"`は書かない |
  | URL で接続する書き方 | `claude mcp add --transport http <名前> <URL>`。JSON では`{"type": "http", "url": "…"}`で、**`"type": "http"`が必須**（`"streamable-http"`も可）。`type`のない`url`だけの項目は stdio とみなされて読み飛ばされる、と書かれている。`--header "Authorization: Bearer …"`でヘッダーを付けられるほか、OAuth にも対応。SSE（非推奨）や WebSocket（`"type": "ws"`）もある | `{"url": "…"}`だけ。`url`があれば Streamable HTTP とみなす（`app/mcp_agent.py`の`load_mcp_servers()`）。ヘッダーや認証の書き方はない |
  | 有効になる範囲 | local：自分だけ・そのプロジェクトだけ（既定）。project：`.mcp.json`をコミットしてチームで共有、そのプロジェクトだけ。user：自分だけ・すべてのプロジェクト。同じ名前があれば local → project → user の順で優先し、項目は混ぜずに丸ごと採用する | この考え方はない。設定を読むのは`app.mcp_agent`だけで、ファイルの場所もコードに固定されている（`MCP_CONFIG = Path(__file__).resolve().parent / "mcp_servers.json"`） |

  - そのほかの違い：
    - **承認**：Claude Code は、対話のセッションで`.mcp.json`（project）のサーバーを使う前に承認を求める（`claude mcp reset-project-choices`でやり直せる）。ただし`claude -p`や Agent SDK では確認なしで読み込まれる。演習のエージェントは、設定に書いてあれば確認なしで起動する
    - **ツール名**：Claude Code では`mcp__<サーバー名>__<ツール名>`（区切りは`__`）。演習は`<サーバー名>_<ツール名>`（区切りは`_`）。どちらも「サーバー名で区別する」考え方は同じ
    - **環境変数の展開**：`.mcp.json`では`${VAR}`や`${VAR:-既定値}`が`command`・`args`・`env`・`url`・`headers`で使えるので、API キーをファイルに書かずに渡せる。演習の設定には展開の仕組みがない
    - **ツールが増えたときの対策**：Claude Code は既定で「ツール検索」が有効で、MCP のツールの説明文を最初から全部渡さず、必要になったときに読み込む（`ENABLE_TOOL_SEARCH`で切り替え）。結果の大きさにも上限がある（`MAX_MCP_OUTPUT_TOKENS`、既定 25,000 トークン）。演習のエージェントは全部のツールを毎回渡すので、STEP 4 でツールが7個に増えたときに入力トークンが増えた
  - 演習の設定を Claude Code の`.mcp.json`に書き直すと、次のようになる（`aws`には`"type": "http"`が要る）

    ```json
    {
      "mcpServers": {
        "glossary": {"command": "uv", "args": ["run", "python", "-m", "app.mcp_server"]},
        "fetch": {"command": "uvx", "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"]},
        "aws": {"type": "http", "url": "https://knowledge-mcp.global.api.aws"}
      }
    }
    ```

- 気づき・疑問：
  - 設定ファイルの形は MCP の仕様には含まれていない。仕様が決めているのは、クライアントとサーバーの間のやりとり（ツール一覧の取得、呼び出し、通信方式、HTTP での認証）だけ。それでも`"mcpServers"`・`"command"`・`"args"`という形は Claude Desktop から広まって事実上そろっており、Claude Code もこれを受け継いでいる（Claude Desktop の設定を取り込む`claude mcp add-from-claude-desktop`まである）。演習の`app/mcp_servers.json`も同じ形をまねているので（`app/mcp_agent.py`のコメント）、stdio のサーバーは設定をそのまま別のクライアントへ持っていける。「サーバーを1つ作れば、クライアントを選ばずに使える」は、仕様（通信の規約）と、事実上の共通形式（設定の書き方）の2つで成り立っている。ただし URL の書き方（`type`の有無）のように、共通形式からずれる部分もある
  - 「有効になる範囲」は、比べても意味がなかった。演習の設定は`app.mcp_agent`という1つのプログラム専用なので、「どのプロジェクトで有効にするか」「誰のための設定か」という問い自体が生まれない。Claude Code は1人が多くのプロジェクトで使う汎用のホストなので、scope が必要になる。scope の有無は設定の書き方の違いではなく、専用アプリか汎用ホストかという、クライアントの性質の違いから来ている。同じ理由で、承認やツール検索のような仕組みも、汎用ホストの側にだけ必要になる
  - 一方で URL の書き方は違い、演習の`{"url": …}`をそのまま`.mcp.json`に貼ると、Claude Code では`type`がないためエラーにならずに読み飛ばされる（ドキュメントの記述。実機では未確認）。「同じ形に見えて細部が違う」ところが一番つまずきやすいと思った
  - Claude Code には「どの範囲で有効にするか」と「誰が承認するか」の仕組みがある。演習のエージェントにはなく、設定ファイルに書いたサーバーはすべて確認なしで起動・接続する。リポジトリに入れた設定は clone した人の環境でコードを実行するので、承認の仕組みが要る理由が分かった
  - 疑問：Claude Code の「ツール検索」のように説明文を後から読み込む方式では、モデルがツールの存在に気づけず呼ばないことはないのか。ツールの数と呼び分けの精度の関係を、自分のエージェントでも試してみたい
