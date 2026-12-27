# 聯盟戰棋 3 徽章局選陣協助器｜公開分享給朋友指南

本工具為**單一純靜態檔案（`index.html`）**，**不需要後端伺服器、不需要 Riot API Key、也不用你手動改版維護**。
每次朋友打開網頁時，瀏覽器會自動抓取：
1. **最新賽季與版本**（`Set 19 · Patch 19.2b` → 未來改版 `S20`、`S21` 會自動切換 `TFTSet` 代碼）
2. **繁體中文英雄、羈絆、門檻與徽章表**（含鍋鏟／平底鍋／不可合成標籤）
3. **官方 Riot Data Dragon 高清頭像與徽章圖示**（自動防破圖備援）
4. **即時百萬場排位數據**（每個主流陣容與每個徽章的平均名次、前四率、吃雞率與羈絆升級幅度）

---

## 怎麼產生一個免費永久網址直接丟給朋友？

### 方法一（最快，30 秒完成，免裝任何工具）：Netlify Drop
1. 開啟 [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. 把整個 **`TFT三徽章協助器`** 資料夾直接拖曳進網頁框內
3. 3 秒後就會拿到一個免費的 `https://xxxx.netlify.app` 永久公開網址，直接丟進 LINE / Discord 給朋友（手機與電腦都能開）！

### 方法二（自訂好看網址，永久免費）：GitHub Pages
1. 在 GitHub 建立一個公開儲存庫（例如 `tft-3emblem`）
2. 上傳這個 **`index.html`**
3. 到儲存庫的 **Settings → Pages → Branch 選 `main` → Save**
4. 1 分鐘後即可透過 `https://<你的帳號>.github.io/tft-3emblem/` 永久分享給所有朋友。

### 方法三（直接傳檔案）：
直接把 `index.html` 檔案傳給朋友，雙擊用 Chrome / Edge / Safari 打開就能直接連線抓最新數據運作。
