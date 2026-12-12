# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
  - STEP 1（ベースライン）：合格（段階0 `28 passed in 7.72s`、段階1 `pass_rate: 1.00`, `citation_rate: 1.00`, 3件すべて合格、平均 2.6 秒）
  - STEP 2（`出典の指示なし`）：不合格（段階0 `28 passed in 8.46s` は通過、段階1で `lec01-5steps`, `lec02-lora`, `lec03-loop` の全3件が「出典 ✗」「根拠の回 ✗」で不合格、終了コード `1`、`pass_rate: 0.00`, `citation_rate: 0.00`）
  - STEP 3（`元に戻した`）：合格（段階0 `28 passed in 8.09s`、段階1 3件すべて合格、平均 2.6 秒）
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
  - MLflow で STEP 1（run: `f635fa8`）と STEP 2（run: `出典の指示なし`）の条件（Parameters）を比較すると、モデルやツール、検索索引（`index_sha`）、評価セットは同一で、変化したのは `instructions_sha`（`b922c00126d0` → `f5b3ae3f5037`）と `git_dirty`（`False` → `True`）のみだった。
  - トレース内の `search_materials` span の出力には `"lecture"` と `"page"` が正しく含まれており、検索ツール自体は正常に動作していた。よって、原因は検索ではなく `app/agent.py` の `INSTRUCTIONS` から「第N回・PDF p.N」形式で出典を付ける指示行を削除したことだと切り分けられた。
- 気づき・疑問：
  - テスト（`pytest`）は偽モデル（`TestModel` / `FunctionModel`）を使うため、プロンプト1行削除による品質低下を検知できなかったが、品質ゲートの段階1（実 LLM 実行＋ルール判定）では確実にブロックできた。
  - Windows 環境でチェックアウトしたため `data/eval/lec08_regression.jsonl` の改行コード（CRLF）の違いで `eval_set_sha` がベースライン（LF）と異なり、段階0で「物差し（評価セット）」の変化として検出された（指示などの変化を正確に指紋で捉える仕組みが分かった）。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
  - `app/gate.py` に複数ページ表記（`第2回・PDF p.51, p.52` や `p.51、p.52` など）にも対応した正規表現 `CITATION_PAGES` と、回答文から `(回, ページ)` の集合を取り出す `extract_cited_pages()` を追加した。
  - `CHECK_NAMES` に `"cited_pages_retrieved": "出典のページ"` を追加し、`check_answer()` の返す辞書に `"cited_pages_retrieved": bool(cited_pages) and cited_pages <= retrieved` を実装した（出典が1件以上あり、かつ書いたページがすべて検索結果 `retrieved` の部分集合であることを判定）。
  - `tests/test_gate.py` に `test_cited_pages_retrieved_rule()` を追加し、単一ページ・未検索ページ・複数ページ・読点後の数字を含む本文（例：`p.52、2つの理由`）・出典なしのケースを検証できるようにした。
- 結果：
  - `check_answer('固定します（第2回・PDF p.52）', ['search_materials'], [], 2, {(2, 52)})` → `cited_pages_retrieved: True`
  - `check_answer('固定します（第2回・PDF p.99）', ['search_materials'], [], 2, {(2, 52)})` → `cited_pages_retrieved: False`
  - `uv run pytest -q` → `29 passed in 10.67s`（追加テスト含め全件通過）
  - `uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加` → 段階0（`29 passed in 9.95s`）・段階1（全3件が「出典 ✓ 検索 ✓ 検索エラーなし ✓ 根拠の回 ✓ 出典のページ ✓」で合格、`pass_rate: 1.00`）とも合格。
- 気づき・疑問：
  - LLM による採点（LLM-as-a-Judge）を使わなくても、ツール戻り値 `retrieved` と正規表現＋集合の部分集合演算（`cited_pages <= retrieved`）だけで、「検索していないページを捏造するハルシネーション」を低コスト・高速・決定論的に検知できるのが実用的だった。
  - なお、今回は範囲表記（例：`p.51-53`）の間のページ（p.52）までは展開せず明示された数字のみを検証しているため、将来範囲表記が多く出る場合は連番展開の検討余地がある。
