# NVIDIA Nemotron 3.5 Bolt 本機測試報告

- 作者：[daniel29348679](https://github.com/daniel29348679)
- 測試時間：`2026-10-18T12:55:03-07:00` 至 `2026-10-18T13:00:18-07:00`（America/Los_Angeles）。
- 狀態：已依舊方法嘗試全部 12 筆；5 筆 short 請求成功，4 筆 long 與 3 筆 xlong 失敗。
- short 平均生成速度為 **4.97 ± 0.11 tokens/s**；其餘兩組無有效速度，不能建立完整的三組比較。

## 結論與失敗原因

[Ollama 官方模型頁](https://ollama.com/library/nemotron-3.5-bolt)在本次查閱時明列 Apple Silicon／Metal 尚未支援。短提示可以生成，不代表整個模型包已能在這台 Mac 穩定使用。

本機原始紀錄顯示，每次切到 long／xlong 時，Metal 找不到 `kernel_mul_mm_id_map0_ne20_9_ne02=240`，接著推論程序發生 `SIGSEGV`，API 回傳 HTTP 500。macOS 崩潰堆疊頂端為 `ggml_metal_pipeline_max_theads_per_threadgroup` 與 `ggml_metal_op_mul_mat_id`。這支持目前模型包／執行器的 Metal 相容性問題；本次未完成程式碼層面的根因驗證。

保留原始失敗後，另以相同 long 提示做 1 次診斷：`num_ctx=16384`、`draft_num_predict=0`、`num_predict=8`。執行命令確認未載入草稿模型，仍出現相同 Metal kernel 缺失與 HTTP 500 `unexpected EOF`。這次診斷同時改了 context 與草稿設定，結果只能說明該組設定仍然失敗；沒有產生可取代原測試的成功樣本。後續 xlong 診斷未執行。

## 環境與模型

- Apple M5 Pro / 64 GB；macOS `27.2`；Ollama `0.40.6`；Python `3.14.4`。
- 模型：`nemotron-3.5-bolt:latest`；架構 `nemotron_h_moe`；主模型 `74.0B`；量化 `IQ2_XXS`；下載大小 `24.75 GB`（十進位）。
- 模型 digest：`d6d3deeca27134af015d1ab4d57ee655dd6d624dbef4f5dfd18f4b54f76bb554`。
- 接上 AC；實測 AC `powermode=1`。本次未修改電源設定，以 `caffeinate -i` 防止閒置睡眠。
- short / long 沿用伺服器預設，實際載入 context 131,072；xlong 設定並載入 16,384。這是容量，不能當作實際輸入 token 數。
- 主測試保留預設 thinking=`true`、`draft_num_predict=7`；紀錄確認 `draft-dflash` 推測解碼與主模型 89/89 層 GPU offload。
- short 正式樣本的草稿 token 接受率合計為 `910/2510 = 36.25%`（來自每次請求的 runtime acceptance 計數，排除冷載入及 warmup）。
- 卸載後首次請求的伺服器 `load_duration`：`6.870 s`；未清除作業系統檔案快取。

## 沿用的測試方法

- 使用既有 [bench.py](../../../bench.py) 的同一組提示：short ×5、long ×4、xlong ×3。冷載入 8 tokens 與 64-token warmup 不納入正式取樣。
- `/api/generate` 串流 API；`temperature=0`、`seed=42`、`keep_alive=10m`。輸出上限為 short 256 / long 512 / xlong 256 tokens。xlong 使用既有語料重複 28 次，設定 `num_ctx=16384`。
- 生成速度 = `eval_count / eval_duration`；端到端速度 = `eval_count / total_duration`。使用伺服器回報計數，時間由奈秒換算為秒。
- TTFT 是 client 收到首個非空思考或回答片段的時間；首個最終回答 token 另行記錄。生成 token 包含思考內容。
- short 已以相同提示 warmup，後續連續重複也可能重用快取；其 prompt eval 速度不能當作未快取的長提示 prefill 能力。本次 long／xlong 失敗，沒有可報告的長上下文 prefill 或快取加速數據。

## 實測結果

| 提示 | 成功 / 嘗試 | 生成 tokens/s（mean ± stdev） | TTFT mean (s) | 端到端 tokens/s mean |
|---|---:|---:|---:|---:|
| short | 5 / 5 | 4.97 ± 0.11 | 0.380 | 4.93 |
| long | 0 / 4 | N/A | N/A | N/A |
| xlong (16K context) | 0 / 3 | N/A | N/A | N/A |

### 完成狀態

- 5 筆成功 short 樣本各生成 256 tokens，均為 `done_reason=length`；各筆思考輸出 1,227 字元，最終回答 0 字元。
- 串流請求完成與模型回答完成分開記錄：5 筆均碰到輸出上限，未量到完整回答的延遲。
- 7 筆失敗樣本保留 HTTP 500 與 client 失敗耗時；失敗耗時不是 TTFT，速度標為 N/A。
- 這是單請求文字吞吐量與相容性測試，未評分正確性、程式碼品質、工具調用或視覺能力。

## 歷史結果參考

下列六月資料由 [2026-06-07 原始報告](../../ollama_0.30.6_update/installed/00_comparison.md)的 JSON 重新計算平均生成速度；本次只重測 Nemotron。

| 模型 | 日期 | short tokens/s | long tokens/s | xlong tokens/s |
|---|---|---:|---:|---:|
| **nemotron-3.5-bolt:latest** | **2026-10-18** | **4.97** | **N/A（失敗）** | **N/A（失敗）** |
| gemma4:26b-nvfp4 | 2026-06-07 | 59.16 | 58.33 | 49.07 |
| gemma4:31b-nvfp4 | 2026-06-07 | 10.41 | 10.27 | 9.14 |
| qwen3.6:27b-mtp-q4_K_M | 2026-06-07 | 19.43 | 20.60 | 15.95 |
| qwen3.6:35b-a3b-coding-nvfp4 | 2026-06-07 | 64.57 | 64.58 | 59.15 |
| qwen3.6:35b-a3b-mtp-q4_K_M | 2026-06-07 | 83.65 | 84.74 | 76.68 |

六月使用 Ollama `0.30.6`、AC `powermode=2`；本次為 `0.40.6`、AC `powermode=1`。short / long 預設 context 未對齊，tokenizer、量化與推測解碼方式也不同。此表僅供歷史參考，不能把差距歸因於單一模型或執行器版本，也不是品質排名。

## 原始紀錄與重現

- [逐筆 Markdown 報告](nemotron-3.5-bolt_latest.md)
- [樣本 JSON](nemotron-3.5-bolt_latest.json)（包含原始計時、停止原因與回答內容欄位）
- [執行環境與完整命令](environment.json)
- [下載模型資訊](model_info.json)
- [原始測試輸出](bench.log)
- [context、解碼與崩潰證據摘要](runtime_evidence.log)
- [主測試 server 記錄](server_run.log)
- [診斷請求與結果](diagnostic.json)／[診斷 server 記錄](diagnostic_server.log)
- [去識別化崩潰堆疊摘要](crash_summary.json)
- [官方相容性聲明查閱記錄](compatibility_source.json)

原始 bench.log 的 CLI 標頭誤讀了視覺投影器的架構與 842M 參數；本報告及樣本 JSON 已使用保存的 `/api/show` 主模型資訊校正為 74B，所有計時保持原值。既有腳本已修正 metadata 解析，並新增串流完成檢查、HTTP 錯誤內容、停止原因與最終回答紀錄。

```sh
TZ=America/Los_Angeles caffeinate -i python3 -u bench.py --models nemotron-3.5-bolt:latest --output-dir results/ollama_0.40.6_update/nemotron_3.5_bolt --timeout 600
```

上方命令已改為本 repository 的腳本與輸出路徑；原次命令及腳本雜湊保留於 environment.json。重跑時請指定新輸出目錄以保留本次紀錄。
本次沒有變更持久模型或伺服器設定，結束後已卸載測試模型。

公開證據副本中的個人 home 路徑已替換為 `${HOME}`；模型計數與計時未變更。
