# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3'})`
- 気づき・疑問：
  - `mcp_servers.json` に `"command"`（stdio：ローカルでサブプロセス起動）や `"url"`（Streamable HTTP：外部サーバーへ接続）を書き足すだけで、エージェント本体のコードを変えずに新しいツールが使えるようになるのが便利。
  - ツール名が「サーバー名_ツール名」で区別されること、また AWS サーバーのようにツール数・説明文が増えると入力トークン数も増えること（715 → 2,230 → 11,152 tokens）がトレースから確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を 1 行だけ追加し、エージェント側（`app/mcp_servers.json`・`app/mcp_agent.py`）は変更せずにツール一覧・質問応答・テストを確認した。
- 結果：
  - `uv run python -m app.mcp_agent --list-tools`：モデルに見えているツールに `glossary_get_lecture_summary` が追加された（7個 → 8個）。
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"`：`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回「ファインチューニングとLoRA」の内容が正しく返った（入力 5,942 tokens / 出力 287 tokens / モデル応答 2 回）。
  - `uv run pytest -q`：`21 passed`（全件通過）。
- 気づき・疑問：エージェントは起動時に MCP サーバーへ公開ツール一覧を問い合わせるため、サーバー側に関数を 1 行登録するだけでクライアント側を変えずに機能追加できると分かった。関数の docstring と型ヒントがそのまま MCP 経由でモデルへの説明文・引数スキーマになる点も理解できた。
