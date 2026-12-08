---
name: write-spec
description: 當使用者要求「寫成開發文件」、「整理成開發規格」或「更新某號開發文件」時使用。負責自動編號並建立或更新開發文件至 ai-deploy/draft/；若使用者同一句話要求直接丟入 pending 池，則接著執行 enqueue-pending 技能。絕對不要順便開發程式碼。
---

# 撰寫開發文件守則（write-spec）

## 執行步驟
1. **同步最新狀態**：先執行 `git pull origin main`。
2. **決定檔名與路徑**：
   - **新需求**：掃描 `ai-deploy/draft/`、`ai-deploy/pending/`、`ai-deploy/in_progress/`、`ai-deploy/done/`、`ai-deploy/failed/` 底下所有 `.md` 檔案，找出目前最大的數字編號後 `+1`（補滿 3 位數，例如最大為 `003` 則新檔為 `004-<簡短英文名>.md`）。
   - **接續修改舊包**（例如使用者指定「更新 005 號」）：直接定位並修改 `ai-deploy/draft/` 裡對應編號的 `.md` 檔。
3. **撰寫標準規格檔**：將內容寫入 `ai-deploy/draft/<檔名>`，必須包含：
   - `# 任務 <編號>：<標題>`
   - `## 目標`（清楚描述要改什麼、做到什麼程度）
   - `## 驗收條件`（必須包含可直接於終端機執行的驗證指令與預期結果）
4. **判斷落點與推送**：
   - **若使用者沒有說要丟入 pending 池**：留在 `ai-deploy/draft/<檔名>`，執行：
     - `git add ai-deploy/draft/<檔名>`
     - `git commit -m "docs(spec): draft <檔名>"`
     - `git push origin main`
   - **若使用者同一句話有明確要求丟入 pending 池**：完成檔案撰寫後，立刻接續執行 `enqueue-pending` 技能將其移至 `ai-deploy/pending/` 並推送。
5. **嚴格禁止**：本技能只負責產生與管理規格檔，完成後回報檔名與所在位置即可，**絕對不要開始寫程式碼或執行 `/run-pipeline`**。
