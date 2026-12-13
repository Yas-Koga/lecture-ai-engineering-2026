# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP1:合格、STEP2:不合格、STEP3：合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：2つのrunで値が違った条件はinstructions_sha であった。検索の結果にはページ番号があったので、原因は出典の指示を消したことと考えられる。また、pass_rate、citation_rate、expected_lecture_rateのいずれも1→0と変化した。
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：




（ログ）
STEP1
Metrics (12)
Search metrics
Metric|Value
pass_rate|1
citation_rate|1
expected_lecture_rate|1
search_error_rate|0
requests_per_question|2
searches_per_question|1
latency_sec|2.316666666666667
latency_sec_median|1.85
latency_sec_max|3.33
input_tokens|8932
output_tokens|523
cost_usd|0.0039871

STEP2
Metrics (12)
Search metrics
Metric|Value
pass_rate|0
citation_rate|0
expected_lecture_rate|0
search_error_rate|0
requests_per_question|2
searches_per_question|1
latency_sec|1.8566666666666667
latency_sec_median|1.85
latency_sec_max|2.07
input_tokens|8943
output_tokens|484
cost_usd|0.0038929000000000004

STEP1
Parameters (13)
Search parameters
Parameter|Value
model|gemini-3.5-flash-lite
instructions_sha|b922c00126d0
tools_sha|a01ada0fa34a
index_sha|600d7a3633d8
embedding_model|gemini-embedding-001 (768次元)
rag_top_k|5
eval_set|data/eval/lec08_regression.jsonl v1
eval_set_sha|c30b872a05e2
judge|ルール判定（LLM 採点なし）
git_commit|8815f8c
git_dirty|False
repeat|1
model_version|gemini-3.5-flash-lite

STEP2
Parameters (13)
Search parameters
Parameter|Value
model|gemini-3.5-flash-lite
instructions_sha|f5b3ae3f5037
tools_sha|a01ada0fa34a
index_sha|600d7a3633d8
embedding_model|gemini-embedding-001 (768次元)
rag_top_k|5
eval_set|data/eval/lec08_regression.jsonl v1
eval_set_sha|c30b872a05e2
judge|ルール判定（LLM 採点なし）
git_commit|8815f8c
git_dirty|True
repeat|1
model_version|gemini-3.5-flash-lite