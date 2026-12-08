# 專案共通守則（AGENTS.md）

## 溝通與原則
- 一律使用繁體中文回應。
- 除非使用者或自動化排程明確點名 `/run-pipeline`，否則**絕對不要**主動執行開發流水線或修改程式碼。

## 任務資料夾結構（固定保留，不可刪除 `.gitkeep`）
所有自動化開發任務皆收斂於 `ai-deploy/` 底下：
- `ai-deploy/draft/`：待確認區（討論中、尚未拍板的開發文件，排程不會碰）。
- `ai-deploy/pending/`：待開發池（已確認上架，等待排程或手動流水線依序取走）。
- `ai-deploy/in_progress/`：開發中佔位鎖（同時最多 1 包）。
- `ai-deploy/done/`：已開發完成、通過閉環驗證並推送 `main` 的歸檔。
- `ai-deploy/failed/`：重試 3 次仍驗證失敗的任務。

## 技能分工
- 撰寫或修改開發文件：使用 `write-spec` 技能。
- 將待確認文件送入待開發池：使用 `enqueue-pending` 技能。
- 執行自動開發流水線：僅於明確點名 `/run-pipeline` 時使用 `run-pipeline` 技能。
