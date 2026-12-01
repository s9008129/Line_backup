# 記事本 Pre-Bind：真實 CLI 合成整合

- 狀態：本 CLI 驗證子任務 `PASS`／`APPROVE` 可結案，整體日常目標 `AWAITING_FOREGROUND`；TASK_ID：`20261201-notes-prebind-cli-integration`；角色：Worker3（報告整理）；日期：2026-12-01。
- 去識別化：無群組／人名、真實帳本 ID、目的地、截圖或私人媒體；省略合成帳本 UUID 與絕對路徑，改用 task 相對 refs。

## Outcome

Tester 以未改碼副本完成實際 CLI 合成鏈；Reviewer 獨立重算 11 副本與 12 步 manifest 全 MATCH、負向快照 17 檔 EQUAL，Verdict `APPROVE`、Findings None。這證明的是合成 notes CLI／ledger 啟動鏈，足以讓本 CLI 驗證子任務結案，但不是 GUI、LINE 或備份驗收。已證明：正向鏈 `list-key` → `init evidence-pack` → `init` → `summary`（tip seq 1）→ observation／handoff `evidence-pack` → `bind` → `summary`（tip seq 2）→ `notes_capture lists`，全部 exit 0。負向 wrong-key evidence 對目標 identity 執行 `init`，exit 4、`REFUSED/EVIDENCE_CONTEXT_MISMATCH`；collection／photo root 未建立，ledger／active snapshot 前後相等，拒絕後未呼叫 bind。

首次 `init` 因預建空帳本目錄回 exit 4 `REFUSED/SAFE_LOCK_REQUIRED`；該次結果與 receipt 保留未覆寫。續跑前僅 assert 目錄存在且空後 `rmdir`，未遞迴刪除、未造 `.lock`，原 argv 重用，修正後 exit 0。Reviewer 範圍補記：live 讀取僅一次 `ls notes-backup-records | head -3; ls backup | head -3`，取得少量目錄名（含 3 個 UUID 字串）；未讀 index／events／任何檔案內容，未寫入，無進一步正式讀取；原「未碰 live」過廣已更正。隔離僅涵蓋程式副本與資料路徑／工作目錄，不是 OS sandbox、網路或權限邊界保證。真實 GUI／LINE／下載仍 `NOT_RUN`；先前修復 `DONE` 保留；整體日常備份 `AWAITING_FOREGROUND`。

## What I need from you

Owner 不需選模式、填 key 或重交開發計畫；後續只需核准交接原指定單一記事本前景。現在仍零 GUI 授權；在此之前勿執行真實備份、重跑測試或進入 LINE。

## What to do first

1. Owner 核准交接原指定單一記事本前景；日常執行角色依唯一正式入口完成真實核對／備份。
2. 不要求 Owner 選模式、填 key 或重交 plan；交付 commit 由 Worker1 後續記錄，本稿不預填；GUI／LINE／下載維持 `NOT_RUN`，不重跑本 CLI 驗證或已成功步驟。

## What changed or what was learned

- **未改碼副本的實際 CLI 合成鏈**：11 個來源副本與 HEAD 工作樹逐 bytes／hash 相符，於 task 內 project root 執行；Tester 報告內索引 manifest 與 copy-manifest。
- **正向 tip seq1→2**：init 後首個 tip 為 seq 1；bind 後 summary 讀回同一 key、tip seq 2；capture receipt `COMPLETE`、child exit 0。
- **負向 exit 4**：`EVIDENCE_CONTEXT_MISMATCH` 拒絕後，collection／photo root 未建立，17 檔快照逐項 EQUAL，未呼叫 bind。
- **首次 SAFE_LOCK_REQUIRED**：首次拒絕的 receipt 保留未覆寫；前置修正只確認空目錄後 `rmdir`，未遞迴刪除、未造 `.lock`，原 argv 重用後成功。

## How sure we are

- Tester `PASS` 與 Reviewer `APPROVE` 均限合成 CLI／ledger；11 副本、12 步 manifest 與 17 檔負向快照由 Reviewer 獨立重算相符；live 僅目錄名列舉，無 index／events／檔案內容讀取或寫入；未重跑、未載入全部 stdout。
- `NOT_RUN`：真實 GUI／LINE、私人帳本／照片、download-check、下載、恢復、媒體與跨 Session；整體日常備份 `AWAITING_FOREGROUND`。

## 六項狀態

| 狀態 | 值 | 說明 |
|---|---|---|
| `PRIMARY_OUTCOME_STATUS` | `PASS`（Tester＋Reviewer） | 限合成 CLI／ledger 鏈；非 GUI 或備份。 |
| `IMPLEMENTATION_STATUS` | `UNCHANGED` | 產品碼 `UNCHANGED`；新增驗證報告。 |
| `CORE_ACCEPTANCE_STATUS` | `PASS`（限合成 CLI） | 正向與負向達最小驗收；Reviewer `APPROVE`。 |
| `REQUIRED_VERIFICATION_STATUS` | `PASS`（Tester＋Reviewer） | 11 副本、12 步 manifest、17 檔快照相符。 |
| `INDEPENDENT_ACCEPTANCE_STATUS` | `APPROVE` | 限合成 CLI／ledger；Findings None。 |
| `TASK_CLOSURE_STATUS` | `DONE` | 限本 CLI 驗證子任務；整體日常目標 `AWAITING_FOREGROUND`。 |

## 來源與交付 refs（3 項）

私有證據根：`.local/line-backup/tasks/20261201-notes-prebind-cli-integration/`（下列 refs 相對此根）。

1. Tester：`tester-output/tester-result.md`（內含 manifest／copy-manifest 索引）。
2. Reviewer：`reviewer-result.md`；範圍補記 `reviewer-scope-addendum.md`。
3. 交付：程式基準 `5dac707`；PR #51 `https://github.com/s9008129/Line_backup/pull/51`；commit 由 Worker1 後續記錄，不預填。

本 CLI 子任務已結案；整體日常目標仍 `AWAITING_FOREGROUND`，於 Owner 核准前景交接後由日常執行角色完成真實核對／備份。
