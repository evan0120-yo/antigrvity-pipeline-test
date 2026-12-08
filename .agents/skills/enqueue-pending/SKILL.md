---
name: enqueue-pending
description: 當使用者明確要求「丟入 pending 池」、「移到 pending 池」或「把某號開發文件送進 pending」時使用。負責將指定開發文件從 ai-deploy/draft/ 移動到 ai-deploy/pending/ 並推送到 main。絕對不要順便開發程式碼。
---

# 任務上架守則（enqueue-pending）

## 執行步驟
1. **同步最新狀態**：先執行 `git pull origin main`。
2. **鎖定目標檔案**：
   - 若使用者指定編號（例如 `004` 或 `005`），到 `ai-deploy/draft/` 找出對應編號的 `.md` 檔。
   - 若使用者未指定編號（例如說「把剛剛那份丟入 pending 池」），找出目前對話中最新建立或討論的 `ai-deploy/draft/` 檔案。
   - 若 `ai-deploy/draft/` 找不到對應檔案，請明確回報並停止。
3. **上架前檢查**：確認檔案內包含「目標」與可執行的「驗收條件」；若缺少則先提醒使用者補齊，不要硬推。
4. **移動並推送**：
   - `git mv ai-deploy/draft/<檔名> ai-deploy/pending/<檔名>`
   - `git add -A`
   - `git commit -m "chore(pipeline): enqueue <檔名> to pending"`
   - `git push origin main`
5. **嚴格禁止**：推送完成後回報「已將 `<檔名>` 移入 `ai-deploy/pending/`」並結束，**絕對不要主動開始開發或觸發 `/run-pipeline`**。
