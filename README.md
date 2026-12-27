# QtOrderRelease

QtOrder 與 QtTrade 的官方發布中心，透過 GitHub Pages 提供最新版本下載、版本說明與檔案雜湊值（SHA-256），並於建置時輸出更新清單。

## 線上位址

- 發布中心：`https://projectontitan.github.io/QtOrderRelease/`
- QtOrder 更新清單：`https://projectontitan.github.io/QtOrderRelease/update.json`
- QtTrade 更新清單：`https://projectontitan.github.io/QtOrderRelease/qttrade/update.json`
- QtTrade 使用手冊：`https://projectontitan.github.io/QtOrderRelease/qttrade/manual/`

## 產品與交付檔案

| 產品 | 券商代碼 | 發布紀錄 | 更新清單 | 標籤前綴 |
| --- | --- | --- | --- | --- |
| QtOrder | `taishin`、`zf-mega`、`capital` | `data/releases.json` | `update.json` | `v` |
| QtTrade | `kgi` | `data/qttrade/releases.json` | `qttrade/update.json` | `qttrade-v` |

每個版本、每家券商的下載檔案：

| 種類 | 檔名 | 用途 |
| --- | --- | --- |
| 安裝程式（`installer`） | `Setup_<產品>_<券商>_v<版本>.exe` | 第一次安裝建議使用，會自動安裝必要元件並建立捷徑 |
| Zip 版（`portable`，選填） | `<產品>_<券商>_v<版本>_portable.zip` | 免安裝，解壓縮後即可使用，之後同樣自動更新 |
| 更新套件（`update`） | `<產品>_<券商>_v<版本>.zip` | 供啟動器自動更新使用，無法單獨安裝；更新清單只指向它 |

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
