# Ollama 速度報告 — `nemotron-3.5-bolt:latest`

- 開始: `2026-10-18T12:55:03-07:00`
- 結束: `2026-10-18T13:00:18-07:00`
- 架構: `nemotron_h_moe`
- 參數量: `74.0B`
- 量化格式: `IQ2_XXS`
- 模型檔大小: `24.75 GB`
- 第一次冷啟動載入時間: `6.87 s`

## 量測說明

- 透過 Ollama `/api/generate` 串流 API 量測；以伺服器回報的 `eval_count / eval_duration` 計算純生成 tokens/s。
- `prompt eval tokens/s` = `prompt_eval_count / prompt_eval_duration`；重複提示可能命中快取，不能直接視為未快取的 prefill 速度。
- `e2e tokens/s` = `eval_count / total_duration`，含 prompt prefill。
- TTFT 為串流首個 token 抵達 client 的 wall-clock 時間。
- 全部測試使用 `temperature=0`、`seed=42`，`keep_alive=10m`，先 warmup 再取樣。
- xlong 強制 `num_ctx=16384`，使用既有語料重複 28 次；本次未取得有效 token 計數。

## 摘要

| 提示 | 成功 / 嘗試 | 生成 tokens/s（mean ± stdev） | TTFT mean (s) | 端到端 tokens/s mean |
|---|---:|---:|---:|---:|
| short | 5 / 5 | 4.97 ± 0.11 | 0.380 | 4.93 |
| long | 0 / 4 | N/A | N/A | N/A |
| xlong (16K context) | 0 / 3 | N/A | N/A | N/A |

## 每次取樣明細

| # | prompt | ok | gen tok/s | prompt tok/s | e2e tok/s | TTFT (s) | prompt_n | eval_n | think chars | resp chars | wall (s) |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | short | ✅ | 5.14 | 86.43 | 5.10 | 0.418 | 32 | 256 | 1227 | 0 | 50.18 |
| 2 | short | ✅ | 4.92 | 79.57 | 4.88 | 0.451 | 32 | 256 | 1227 | 0 | 52.45 |
| 3 | short | ✅ | 4.98 | 95.44 | 4.95 | 0.339 | 32 | 256 | 1227 | 0 | 51.77 |
| 4 | short | ✅ | 4.82 | 90.86 | 4.79 | 0.356 | 32 | 256 | 1227 | 0 | 53.48 |
| 5 | short | ✅ | 4.97 | 95.76 | 4.94 | 0.337 | 32 | 256 | 1227 | 0 | 51.80 |
| 6 | long | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 0.08 |
| 7 | long | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 8.21 |
| 8 | long | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 6.44 |
| 9 | long | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 6.30 |
| 10 | xlong | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 6.25 |
| 11 | xlong | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 4.75 |
| 12 | xlong | ❌ HTTPError: HTTP Error 500: Internal Server Error | - | - | - | - | - | - | - | - | 3.25 |


## 成功樣本的完成狀態

| # | prompt | 停止原因 | 最終回答字元 | 首個最終回答 token (s) |
|---:|---|---|---:|---|
| 1 | short | length | 0 | 未產生 |
| 2 | short | length | 0 | 未產生 |
| 3 | short | length | 0 | 未產生 |
| 4 | short | length | 0 | 未產生 |
| 5 | short | length | 0 | 未產生 |

成功代表串流請求完成；5 筆皆到達 256-token 上限且只有思考輸出，沒有完整最終回答。TTFT 計入思考片段。long / xlong 失敗不能視為 0 tokens/s；環境、崩潰原因與診斷見 [完整報告](00_comparison.md)。
