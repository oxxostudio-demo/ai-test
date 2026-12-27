---
name: mini-game-gh-pages
description: 當使用者要求製作網頁小遊戲或更新遊戲時觸發。自動採用手機觸控優先排版，建立指定名稱的獨立網頁/資料夾，並透過 GITHUB_TOKEN 自動推送至 oxxostudio-demo/ai-test 的 gh-pages 分支。
---

# 小遊戲自動開發與 gh-pages 部署規範

## 1. 固定部署資訊
- **GitHub 帳號**：`oxxostudio-demo`
- **儲存庫 (Repository)**：`https://github.com/oxxostudio-demo/ai-test.git`
- **目標分支**：`gh-pages`（若遠端尚無此分支則自動建立）
- **公開網址格式**：`https://oxxostudio-demo.github.io/ai-test/<網頁名稱>/`

## 2. 檔案與網頁名稱規則
- **若使用者有指定網頁名稱**（例如「網頁名稱叫 `snake`」）：建立獨立子資料夾 `<網頁名稱>/index.html`，將完整遊戲（CSS 與 JavaScript）包在同一個 HTML 檔案內，避免外部相依套件或覆蓋其他遊戲。
- **若使用者未指定網頁名稱**：請根據遊戲主題自動產生一個簡短、全小寫英文的資料夾名稱（例如 `guess-number`、`breakout`），不得直接覆蓋根目錄。
- **網頁 `<title>`**：自動填入該遊戲的中文名稱。

## 3. 手機觸控優先開發標準
- 預設針對手機直式螢幕設計，採用大字體、大按鈕，方便單手操作。
- 加入 `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">`，並確保所有輸入框 `font-size` 至少為 `16px`（防止 iOS 自動放大畫面）。
- 支援觸控事件（`touchstart` / `click`），並加上基本的遊戲結束與「再玩一次」按鈕。

## 4. 自動推送至 gh-pages 流程
1. 程式碼完成後，先在本地檢查無語法錯誤。
2. 讀取環境變數 `GITHUB_TOKEN`（已透過 Network Secret 代理設定連向 `github.com` 與 `api.github.com`），**絕對不要將 Token 寫入任何程式碼、設定檔或提交紀錄中**。
3. 設定 Git 提交者為獨立小號身分：
   - `git config user.name "oxxostudio-demo"`
   - `git config user.email "oxxostudio-demo@users.noreply.github.com"`
4. 先確認並切換至 `gh-pages` 分支（`git checkout -B gh-pages`），若遠端已有其他遊戲資料夾，務必先 `git pull origin gh-pages --rebase` 拉取最新內容，避免覆蓋之前做好的遊戲。
5. 僅加入本次新增/修改的 `<網頁名稱>/` 資料夾並提交（commit message 格式：`feat: add <網頁名稱> mini game`）。
6. 執行 `git push origin gh-pages`。

## 5. 完工回報
- 確認推送成功後，立即發送通知給使用者。
- 回報內容必須附上可直接點擊試玩的 GitHub Pages 公開網址：`https://oxxostudio-demo.github.io/ai-test/<網頁名稱>/`（並提醒 GitHub Pages 約需 30～60 秒生效）。
