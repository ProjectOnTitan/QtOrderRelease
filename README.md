# QtOrderRelease

QtOrder 與 QtTrade 的官方發布中心，透過 GitHub Pages 提供最新版本下載、版本說明與檔案雜湊值（SHA-256），並於建置時輸出更新清單。

## 線上位址

- 發布中心：`https://projectontitan.github.io/QtOrderRelease/`
- QtOrder 更新清單：`https://projectontitan.github.io/QtOrderRelease/update.json`
- QtTrade 更新清單：`https://projectontitan.github.io/QtOrderRelease/qttrade/update.json`

## 產品與交付檔案

| 產品 | 券商代碼 | 發布紀錄 | 更新清單 | 標籤前綴 |
| --- | --- | --- | --- | --- |
| QtOrder | `taishin`、`zf-mega`、`capital` | `data/releases.json` | `update.json` | `v` |
| QtTrade | `kgi` | `data/qttrade/releases.json` | `qttrade/update.json` | `qttrade-v` |

## 本機開發與驗證

需要 Node.js 22 以上版本：

```powershell
npm ci
npm test          # 執行驗證與規則測試
npm run check     # 檢查各產品的發布紀錄格式與規則
npm run build     # 驗證並輸出靜態網站至 _site/
```

本機預覽請透過靜態伺服器開啟 `_site/`（直接以 `file://` 開啟無法讀取 JSON）：

```powershell
python -m http.server 8080 --directory _site
```
