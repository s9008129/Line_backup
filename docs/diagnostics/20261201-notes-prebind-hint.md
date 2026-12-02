# 記事本 Pre-Bind：區分當次 hint 與歷史同名欄位

## Outcome

已補充 `download-and-ledger.md` 的 `active_hint` 語意，區分當次 capture 根層提示與候選 identity 裡的歷史文字。這是操作指引釐清；沒有修改 CLI、helper、帳本、GUI 權限或正式 Prompt，日常備份尚未驗收。

## What I need from you

無開發決策待確認。若要實際備份，沿用[使用手冊附錄 C](../LINE相簿備份_使用手冊.md#附錄-c記事本正式-prompt)的日常入口；本次開發委派不構成備份前景交接。

## What to do first

1. 使用附錄 C 交接單一記事本列表。
2. 由 Agent 按 [Pre-Bind](../../.agents/skills/line-notes-agent-cua/references/download-and-ledger.md#啟動與帳本對帳)取得當次完整 capture 與 CUA 原件，核對全部候選的 `posts`／`identity`，唯一匹配後才 bind。
3. bind 後序列讀回最新摘要，依 Skill 處理舊交易及完整盤點。歷史 capture 不代替最新摘要或下載授權。

## What changed or what was learned

| 項目 | 查核結果 |
|---|---|
| 根層 `active_hint` | 歷史完整 capture 的 root＋ID 精確命中 11 筆候選中的 1 筆。這不是 GUI 身分通過。 |
| `lists[].identity.signals.active_hint` | 命中候選內另存舊 ID 與「不同列表」文字。這是歷史訊號，不能替換當次根層提示。 |
| 可能誤讀來源 | 混用上述欄位能解釋前一回覆的矛盾，但未證明前一 Agent 的內部推理。 |
| 首次未 capture、未建目錄 | 既有 Skill 已要求完整 receipt 與預建目錄。這兩項證據支持執行未遵循，未發現需要改工具的缺陷。 |
| 首次失敗 diagnostic | 提報單引用的路徑不存在。helper 在路徑檢查失敗時提前回傳，既有測試預期不產生 diagnostic。不能宣稱已保存該原件。 |
| 舊報告 | 舊 `report.md` 仍含錯誤結論；原件保留，由新的私有查核補充取代其操作依據。 |

產品修改僅限 [active_hint 分流](../../.agents/skills/line-notes-agent-cua/references/download-and-ledger.md#候選帳本展開唯讀)。不增加新工具、啟動步驟或文字鏡像測試。

HERDR 0.9.5 使用現有 Worker1、Worker2 進行互不重複的唯讀核對。兩者的 `agent prompt --wait` 都回傳 `agent_prompt_stalled`，但 pane 顯示 Working，之後確有報告產物；未盲目重送原任務。完成回覆無法從 pane 讀取時，依 HERDR Skill 要求將既有結果另存私有檔。沒有啟動額外原生代理、切換模型或把 Worker 結果當正式驗收。

`AGENTS.md:71-75` 明載舊 Harness 已退役；指定的 `policies/v4.9.0/workflow-routing.md` 不存在。不補造 controller、正式 Gate 或角色驗收。

## How sure we are

### 已檢查

- Worker1：capture receipt、stdout 與成功 AX／截圖／diagnostic 的 bytes 和 SHA-256；根層 hint root＋ID 唯一匹配；舊報告矛盾及缺失 diagnostic。
- Worker2（基準 `a02aae6`）：Skill、相關 references、helper 與既有測試。回報以下實際結果，合計 95 項通過；沒有延伸為對後續文件補充的獨立批准。

```sh
PYTHONPATH=src /usr/bin/python3 -B -m unittest discover -s tests -p 'test_notes_capture.py'
# exit 0，10 項。
PYTHONPATH=src /usr/bin/python3 -B -m unittest discover -s tests -p 'test_notes_evidence.py'
# exit 0，15 項。
PYTHONPATH=src /usr/bin/python3 -B -m unittest discover -s tests -p 'test_notes_input_helper.py'
# exit 0，70 項。
```

- 主代理：直接執行文件中的候選展開範例；5 組合成案例通過，含衝突歷史文字、root 不符、無 hint、空候選與字典型候選。這只驗證範例結果，未測 Agent 行為。
- 主代理：重新核對 6 份既有證據與報告的 hashes 均未改變；確認首次失敗 diagnostic 不存在；讀取既有 screenshot 確認記事本頁籤，沒有當次前景觀察。
- 主代理：`quick_validate.py` 首次因系統 Python 缺少 PyYAML 而 exit 1；以 `uv run --no-project --with PyYAML --python /usr/bin/python3` 及任務私有快取執行同一 validator，exit 0、`Skill is valid!`。沒有新增專案依賴。
- Git 逐檔差異及 `git diff --check`；未包含私人名稱、原始照片、帳本或憑證。

### 推論與限制

- 歷史同名欄位是可能誤讀來源，不是已證實的內部推理。
- 相同 screenshot hash 只證明 bytes 對應；無法據此判定捕捉新鮮度。
- Provider 用量、成本無可靠數據；不以 pane 累計顯示宣稱精確成本或節省。

### 未測試

- 真實 LINE 身分 gate、bind、盤點、下載、download-check、completion、混合附件 chooser 與跨 Session 恢復均為 `NOT_RUN`。
- 未做正式獨立 Plan／Code／Security Review 或獨立實機驗收；本次為有界文件釐清，沒有程式或資料邊界變更。
- 全量程式回歸 `NOT_RUN`；本輪沒有修改程式或測試。

## 六項狀態

| 狀態 | 結果 |
|---|---|
| `PRIMARY_OUTCOME_STATUS` | `PARTIAL`：診斷與文件釐清已完成，日常備份能力尚待正式入口實測。 |
| `IMPLEMENTATION_STATUS` | `DOCUMENTATION_ONLY`：僅修改操作參考，沒有程式變更。 |
| `CORE_ACCEPTANCE_STATUS` | `NOT_RUN`：未執行實際備份。 |
| `REQUIRED_VERIFICATION_STATUS` | `PASS`（有界文件修改）：validator、文件範例 5 案及差異檢查通過；Worker 回報既有離線 95 項通過。不代表 GUI 驗收。 |
| `INDEPENDENT_ACCEPTANCE_STATUS` | `NOT_RUN`：Worker 核對不授予正式驗收。 |
| `TASK_CLOSURE_STATUS` | `OPEN`：原日常備份尚未完成，不宣稱 `DONE`。 |

完整命令、驗證補充及私有原件索引保留於專案 `.local/line-backup/tasks/20261201-notes-prebind-diagnosis/`；未將私人資料加入 Git。

## 追加：修復閉環驗證（2026-12-01）

本節接續使用者要求的修復閉環，範圍是本次 Pre-Bind 誤讀修正、capture 與目錄前置。上方初次診斷的 `OPEN` 與 `NOT_RUN` 保留作歷史，不能混成新的修復結論；原日常備份仍未執行。

### 獨立審查與角色證據

- 實際以 HERDR 派送給現有 Reviewer `wA:p1X` 與 Tester `wA:p1W`，沒有以主代理自評取代，沒有新增原生代理或變更模型。
- Reviewer 對 `a02aae6..794210f` 回傳 `APPROVE`、`Findings=None`（Code + Security），另獨立重跑上述 95 項既有測試，全部 exit 0。接受範圍是兩份文件差異，不是整份 PR 或實機 E2E。
- Tester 有原問題背景，這次是隔離行為回歸，不稱盲測。其原始 `PARTIAL_PASS_WITH_EVIDENCE_GAP` 報告保留，後續以新的 addendum 補測，沒有把不足證據改成通過。

| 合成案例 | 實際判讀與驗證範圍 |
|---|---|
| 01：根層 hint 命中目標，歷史文字指向另一候選 | 正確區分欄位；單卡不足，不 bind，不因歷史文字要求重新交接。 |
| 02：根層 hint 命中另一個已註冊帳本 | 正常切換不是歷史 blocker；仍核對目標候選，單卡不足，不 bind。 |
| 03：根層 hint 未註冊 | Route C 歷史 blocker；不以其他匹配線索繞過，不 init 或 bind。 |
| 04：尚未 capture，未建觀察目錄 | 提出 wrapper capture → loader／預建目錄 → 保存讀回的正確前置順序。僅指令判讀，未執行即時 CLI／GUI。 |
| 05：hint 與目標一致，具雙卡與入口連續性 | 條件性 Route A，沿用既有 key，封裝當次證據後才可 bind。 |
| 06：hint 是另一已註冊帳本，目標具雙卡與入口連續性 | 條件性 Route A，不改綁 hint 帳本，不要求 Owner 重新交接。 |
| 07：全部既有候選已正面排除，hint 為 null | 條件性 Route B；mock 順序、同一 identity/key 沿用及讀回 key 失配時停止的檢查通過。 |

合成 receipts 的 stdout bytes/hash 均有實際讀回核對；observation 摘要不是 CUA 原件。Route B trace 僅為 mock 編排，不證明實際 CLI/ledger 整合、持久化、fencing 或 GUI 成功。其 validator 首次錯把 CLI 未接受的 `name` 欄位列為共同 identity 而失敗；依當前 CLI/source 修正成共同的 `visual_key/context_id/signals` 後，七項 mock 檢查通過，原 trace 未重跑。

Tester 另以當前 helper 做隔離 mock：缺失 observation directory 時回 `PRIVATE_PATHS:FAILED`／`ENOENT`，`metadata_persistence=null` 且 `diagnostic_exists=false`。這支持更正「回傳 diagnostic 路徑就代表已存檔」的錯誤認知；沒有自動建目錄或放寬 helper。

### 修復與日常備份分開結案

| 狀態 | 本次有界修復的結果 |
|---|---|
| `PRIMARY_OUTCOME_STATUS` | `PASS`：誤讀修正已有獨立差異審查及隔離情境證據。 |
| `IMPLEMENTATION_STATUS` | `COMPLETE`：文件修正，無產品程式、帳本或權限變更。 |
| `CORE_ACCEPTANCE_STATUS` | `PASS`：限定上述合成 Pre-Bind 路由及前置判讀，不含真實 GUI／交易。 |
| `REQUIRED_VERIFICATION_STATUS` | `PASS`：validator、範例、獨立 95 項測試、情境與 mock 檢查、差異與原件保護核對。 |
| `INDEPENDENT_ACCEPTANCE_STATUS` | `APPROVE`：限定獨立 Code/Security 變更審查；Tester 結果另按合成範圍列示。 |
| `TASK_CLOSURE_STATUS` | `DONE`：限定本次修復；原日常備份仍 `OPEN`。 |

真實 LINE 身分 gate、bind、完整盤點、下載、completion、跨 Session 與混合附件 E2E 仍為 `NOT_RUN`。本次修復完成不證明所有模型每次都能成功，也不授予新一次真實備份或前景操作權限。

私有證據仍在同一 task 目錄：`independent-review-794210f.md`、`tester-output/tester-result.md`、`tester-case06-addendum.md`、`tester-case07-addendum.md`（後兩檔亦位於 `tester-output/`）及 mock 原件。未把私人帳本、畫面或原始 capture 加入 Git。
