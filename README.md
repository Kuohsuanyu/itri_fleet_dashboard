# itri_fleet_dashboard

車隊系統的網頁:即時儀表板、管理頁、手機 App。純 HTML / CSS / JavaScript,不用編譯。

## 目錄

- [這個倉庫在整套系統的位置](#這個倉庫在整套系統的位置)
- [有哪些頁面](#有哪些頁面)
- [車輛卡片上的內容](#車輛卡片上的內容)
- [檔案](#檔案)
- [修改畫面](#修改畫面)
- [手機 App 與通知](#手機-app-與通知)

## 這個倉庫在整套系統的位置

| 倉庫 | 內容 |
|---|---|
| [itri_fleet_guide](https://github.com/Kuohsuanyu/itri_fleet_guide) | 使用說明,先看這個 |
| [itri_fleet_server](https://github.com/Kuohsuanyu/itri_fleet_server) | 車隊連結:接收資料、登記車輛、警報 |
| [itri_fleet_database](https://github.com/Kuohsuanyu/itri_fleet_database) | 資料庫 |
| **itri_fleet_dashboard** | 儀表板網頁(這裡) |
| [itri_fleet_agent](https://github.com/Kuohsuanyu/itri_fleet_agent) | 車端程式 |

不能單獨放到 GitHub Pages:畫面需要伺服器提供即時資料、登入和推播。
跟 `itri_fleet_server` 放在同一層,伺服器會自己載入。

## 有哪些頁面

| 網址 | 內容 | 從哪裡開得到 |
|---|---|---|
| `/` | 即時儀表板 | 儀表板網址 |
| `/admin/robots` | 新增、撤銷車輛 | 只有管理埠 8081 |
| `/admin/vehicle` | 單台車的名稱、場域、欄位對應 | 只有管理埠 8081 |
| `/admin/topics` | 每個 topic 的趨勢圖、下載 CSV | 只有管理埠 8081 |
| `/admin/alerts` | 預警規則 | 只有管理埠 8081 |
| `/admin/events` | 上下線、錯誤、登記紀錄 | 只有管理埠 8081 |
| `/admin/system` | 資料庫用量、推播裝置 | 只有管理埠 8081 |

## 車輛卡片上的內容

- **固定欄位:** 電量、速度、電壓、驅動板、錯誤(提醒 / 警告 / 嚴重)、任務。
- **各車種自己的欄位:** 在「設定」頁的「這種車特有的數值」加。
- **標示「(舊)」的數字:** 那個感測器已經停止回報,顯示的是最後一次的值。
- 有兩個以上的場域時,卡片會依場域分組。

## 檔案

| 檔案 | 內容 |
|---|---|
| `web/index.html`、`app.js` | 儀表板 |
| `web/style.css` | 共用樣式,顏色都定義在最上面 |
| `web/shell.js` | 上方列、手機選單、通知按鈕 |
| `web/push.js`、`sw.js`、`manifest.json` | 手機 App 與推播 |
| `web/admin_*.html`、`admin_*.js` | 各管理頁,一頁一組 |
| `web/admin_common.js`、`admin.css` | 管理頁共用 |
| `web/login.html` | 登入頁 |
| `version.json` | 版本;主版本要跟伺服器相符 |

## 修改畫面

改完存檔,瀏覽器重新整理就會看到,不用重啟伺服器。

- 卡片長相:`app.js` 的 `bodyHtml()` 和 `cardHtml()`。
- 新增管理頁:加 `admin_xxx.html` 和 `admin_xxx.js`,
  再到 `itri_fleet_server/server/main.py` 的 `ADMIN_PAGES` 加上名稱。
- 車子送來的文字一律要經過 `esc()` 再放進網頁。

## 手機 App 與通知

用 https 網址打開,加入主畫面後按「開啟通知」。步驟見
[使用說明第 5 節](https://github.com/Kuohsuanyu/itri_fleet_guide#5-手機看狀態收通知)。
