# 115學年度校內科展線上報名系統

學生在手機或電腦上填寫報名表（欄位依實施要點附件一報名表與附件三作品安全自我檢核），送出後產生報名編號、可下載 PDF 檔或列印紙本親簽；老師在「老師檢核」分頁逐件勾選紙本、親簽、電子檔、應附文件、海報，並可匯出 Excel。

## 檔案

| 檔案 | 用途 |
|---|---|
| index.html | 學生報名頁（設定都在檔案下方 `CONFIG` 區） |
| admin.html | 老師檢核頁，要輸入檢核密碼才看得到資料（CONFIG 要跟 index.html 填一樣） |
| Code.gs | Google Apps Script 後端，資料存在你的 Google 試算表 |
| manifest.webmanifest、sw.js、icon.svg | 讓網頁可以「安裝」成 APP |

## 一、建立後端（約 5 分鐘）

GitHub Pages 只能放靜態網頁，沒辦法收資料，所以用你自己的 Google 試算表當資料庫。

1. 在 Google 雲端硬碟新增一份試算表，例如「115校內科展報名」。
2. 試算表上方選單：擴充功能 → Apps Script。
3. 刪掉預設內容，把 `Code.gs` 全部貼上，儲存。
4. 左側齒輪「專案設定」→ 最下方「指令碼屬性」→ 新增屬性：名稱 `ADMIN_KEY`，值填你自己的檢核密碼。
5. 右上「部署」→「新增部署作業」→ 類型選「網頁應用程式」：
   - 執行身分：我
   - 誰可以存取：任何人（學生不用登入 Google 也能報名）
6. 第一次會要求授權，按允許。部署後複製「網頁應用程式網址」（結尾是 `/exec`）。
7. 打開 `index.html` 和 `admin.html`，兩個檔案的 `CONFIG` 都把網址貼進 `API_URL: ""` 的引號中。

> 之後如果修改 Code.gs，要用「部署 → 管理部署作業 → 編輯 → 版本選新版本」，網址才會沿用。

## 二、放上 GitHub

1. 在 GitHub 新增一個公開 repository，例如 `science-fair-115`。
2. 把 index.html、admin.html、manifest.webmanifest、sw.js、icon.svg 上傳（Add file → Upload files）。**Code.gs 和你的密碼不用上傳。**
3. Settings → Pages → Source 選 `Deploy from a branch`，branch 選 `main`、資料夾 `/ (root)`，儲存。
4. 一兩分鐘後網址會是 `https://你的帳號.github.io/science-fair-115/`。
   - 學生報名：直接用這個網址（可做成 QR Code），頁面上沒有老師檢核的入口。
   - 老師檢核：網址後加 `admin.html`，只給老師自己用。

## 三、轉成 APP

- **手機（Android／Chrome）**：開老師檢核網址 → 右上選單 →「安裝應用程式」或「加到主畫面」。
- **iPhone／iPad（Safari）**：分享按鈕 →「加入主畫面」。
- **電腦（Chrome／Edge）**：網址列右側的安裝圖示。
- 需要真正的 Android 安裝檔（APK）時，可把網址貼到 PWABuilder 網站產生。

安裝後的 APP 會直接開在老師檢核頁。

## 四、時程設定

已設定的時程（`index.html` 的「重要時程」表）：

- 校內線上報名：116年2月1日（一）至2月19日（五）
- 紙本報名表繳交：116年2月11日（四）至2月19日（五）
- 海報電子檔：116年2月24日（三）前
- 校內科展初選：116年3月3日（三）

`CONFIG.OPEN` 和 `CONFIG.DEADLINE` 控制線上收件的開始與結束時間，目前是 2/1 00:00 到 2/19 23:59。要改時間只要改這兩行；留空就不限制。
`CONFIG.CATEGORIES` 目前沿用114學年度科別，請對照115學年度市科展實施計畫。

## 登入與資料安全

- 學生資料存在你的 Google 試算表，不在 GitHub 上。網頁本身是公開的，任何人知道網址都打得開 admin.html，但只會看到登入畫面。
- 檢核密碼（ADMIN_KEY）存在 Apps Script 的指令碼屬性，由後端比對；密碼錯誤時後端不回傳任何資料。網頁原始碼裡沒有密碼，所以看原始碼也拿不到資料。
- 學生只能「新增」報名，看不到別人的資料。
- 密碼請設長一點，不要給學生；若外流，到指令碼屬性改掉即可，不用重新部署。
- Google 試算表本身不要分享給學生。
