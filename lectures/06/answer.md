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

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
