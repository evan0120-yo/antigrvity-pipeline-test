---
name: run-pipeline
description: 專案自動開發流水線 SOP。嚴格限制：僅在使用者或自動化排程明確指名「/run-pipeline」或「執行 run-pipeline」時才可讀取並執行；日常討論需求、撰寫規格檔或其他一般對話絕對不要主動觸發或讀取此技能。
---

# 開發流水線執行守則（run-pipeline）

## 參數規則
- **本輪上限（`max_tasks`）**：依照呼叫端指令決定（例如「上限 3 包」則 `max_tasks = 3`；若指示「全部清空」則不設上限；若未指定則預設 `max_tasks = 1`）。
- 嚴格保留所有資料夾內的 `.gitkeep`，**絕對不要刪除或移動 `.gitkeep`**。

## 執行步驟（嚴格依序執行，不可跳步）

### 1. 同步最新狀態與防撞鎖檢查
1. 執行 `git pull origin main`。
2. 檢查 `ai-deploy/in_progress/` 內是否有任何 `.md` 檔案（忽略 `.gitkeep`）：
   - **若有檔案**：代表上一輪仍在開發中，立刻回報「`ai-deploy/in_progress/` 已有執行中任務，本輪跳過」並**立即結束**。

### 2. 檢查 `ai-deploy/pending/` 池
1. 列出 `ai-deploy/pending/` 中所有 `.md` 檔案（忽略 `.gitkeep`），依檔名字母與數字順序排序。
2. 若為空，直接回報「`ai-deploy/pending/` 池為空，無待辦任務」並**立即結束**。
3. 取出排序最前面（最小編號）的 **1 個檔案**。

### 3. 插旗佔位（上鎖）
1. 執行 `git mv ai-deploy/pending/<檔名> ai-deploy/in_progress/<檔名>`。
2. 立刻執行：
   - `git add -A`
   - `git commit -m "chore(pipeline): lock <檔名> in progress"`
   - `git push origin main`

### 4. 開發與閉環驗證
1. 完整閱讀 `ai-deploy/in_progress/<檔名>` 中的「目標」與「驗收條件」。
2. 實作所需程式碼或檔案修改。
3. 在終端機實際執行所有「驗收條件」指令：
   - 若失敗，請自行除錯修復並重測（最多重試 **3 次**）。
   - 若重試 3 次仍失敗：還原未通過驗證的程式碼變更，將失敗原因與錯誤日誌附在該任務檔尾端，執行 `git mv ai-deploy/in_progress/<檔名> ai-deploy/failed/<檔名>`，commit 並 push 到 `main` 後**停止本輪並回報**。

### 5. 歸檔與推送 `main`
驗證全部通過後：
1. 在 `ai-deploy/in_progress/<檔名>` 尾端加上一行：`<!-- completed: <UTC時間> -->`。
2. 執行 `git mv ai-deploy/in_progress/<檔名> ai-deploy/done/<檔名>`。
3. 執行：
   - `git add -A`
   - `git commit -m "feat(pipeline): complete <檔名>"`
   - `git push origin main`

### 6. 迴圈判斷
- 本輪已完成數 `+1`。
- 若尚未達到 `max_tasks` 且 `ai-deploy/pending/` 還有下一個 `.md` 檔案，回到 **步驟 1** 繼續下一包。
- 若已達 `max_tasks` 或 `ai-deploy/pending/` 已清空，回報本輪完成清單並結束。
