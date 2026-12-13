# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装（あわせて発展も実施）
- やったこと：
  - `app/gate.py` に、出典に書いたページが検索で取得したページに含まれるかを確かめるルール `cited_pages_retrieved`（表示名「出典のページ」）を足した
  - 回答から `(回, ページ)` を取り出す `cited_pages_of` を追加した。正規表現 `CITATION_PAGES` で「第N回・PDF」に続くページの並びを取り、`p.51, p.52`・`p.51、p.52`・`p.7・p.8` のような複数ページと、`p.51-53` のような範囲にも対応した
  - 出典が 1 つもない回答は、このルールでも不合格にした（空集合は `retrieved` の部分集合になり、何も確かめずに合格になってしまうため）
  - `tests/test_gate.py` に `test_cited_pages_rule` を足した（検索したページ／複数ページ／検索していないページ／一部だけ検索していないページ／別の回／出典なし／範囲）。`data/eval/lec08_gate.json` にルールの説明を足した
- 結果：
  - 手順 4 の確認：p.52 は `'cited_pages_retrieved': True`、検索していない p.99 は `'cited_pages_retrieved': False` になった
  - `uv run pytest -q`：29 passed（足したテストを含む）
  - 手順 5 のゲート実行（`--name ルールを追加`）：合格（終了コード 0）。段階0は 29 passed、「ベースラインから変わったもの: なし」。段階1は退行ケース 3 件（lec01-5steps / lec02-lora / lec03-loop）すべてで「出典のページ ✓」を含む 5 ルールが合格し、合格率 1.00・出典付与率 1.00 でベースラインと同じだった。1 回の質問の時間は平均 15.0 秒・中央値 14.7 秒・最大 18.9 秒で、ベースライン（平均 2.6 秒）より大きく遅かったが、品質の判定には影響しなかった
- 気づき・疑問：
  - ルールを足すと判定の物差しが変わるが、`eval_set_sha` は退行ケースのファイルしか見ていないので、実際に「ベースラインから変わったもの: なし」と表示された。ベースラインと公平に比べるには、判定のコード（`check_answer`）の指紋も条件として記録したほうがよいと思った
  - このルールで分かるのは「検索で取得したページか」までで、そのページに回答の内容が本当に書かれているかは分からない。中身の正しさは、第4回の LLM による採点と組み合わせる必要がある
  - 「講義資料第2回 p.52」のように形が崩れた出典は、ページを取り出せないので、このルールでも不合格になる


### 発展（追加で実施）

- やったこと：GitHub の画面ではなく `gh` CLI で進めた
  - `.github/workflows/gate.yml`（`lectures/08/gate.yml` と同じ中身）を `lec08` に commit・push した。最初は gh のトークンに `workflow` の権限がなく、`refusing to allow an OAuth App to create or update workflow ... without workflow scope` で push が拒否された。`gh auth refresh -h github.com -s workflow` で権限を足して通した
  - Actions はすでに有効だった（`gh api repos/<fork>/actions/permissions` で `enabled: true` を確認）。`gh secret set GEMINI_API_KEY` で Actions の secret を登録した
  - `lec08-gate-test` ブランチで、STEP 2 と同じ出典の指示の 1 行を消して push し、`gh pr create --repo <自分の fork> --base lec08` で fork 内の PR（#7）を作った。`--repo` を付けないと upstream 宛ての PR になりかねないので明示した
  - `gh pr checks --watch` で結果を待ち、`git revert --no-edit HEAD` して push、✓ を確かめてから `gh pr close` でマージせずに閉じた
- 結果：
  - ✗ のとき：段階0は 29 passed で通り、「ベースラインから変わったもの: 指示」と出た。段階1では退行ケース 3 件すべてが「出典 ✗・根拠の回 ✗・出典のページ ✗」で不合格（合格率 0.00、出典付与率 0.00）。ジョブは終了コード 1 で ✗ になった。lec02 の回答は「第2回講義資料（p.51, 52）」のように形が崩れた出典を書いていた
  - ✓ のとき（revert 後）：段階0は「ベースラインから変わったもの: なし」、段階1は 3 件とも 5 ルールすべて合格（合格率 1.00、出典付与率 1.00）で ✓ になった
- 気づき・疑問：
  - workflow ファイルは、変更する側の PR で書き換えられてしまう（`if:` を消す、`continue-on-error` を足すなど）。止めるには、`main`／`lec08` にブランチ保護（ruleset）をかけて「品質ゲート」のチェック成功を必須にし、マージ前のレビュー承認も必須にする。さらに CODEOWNERS で `.github/workflows/`、`app/gate.py`、`data/eval/` の持ち主を決め、「Require review from Code Owners」を有効にすれば、ゲートや評価セット・ベースラインの変更には持ち主の承認が要るようになる
  - `pull_request` で走るワークフローは PR 側のブランチの定義で動くので、PR の中で workflow を書き換えると、書き換えた版でチェックが走る。チェックの成否だけでなく、誰が workflow を変えたかをレビューで止める必要がある
  - fork からの PR には secret が渡らないので、外部からの PR では段階0しか走らない。公開リポジトリで段階1を回すなら、承認後に走らせる仕組みが要る
