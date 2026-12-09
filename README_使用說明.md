# 東京慢旅｜2026旅伴手帳 原始碼

本包為已發布網站的完整靜態原始碼，包含修訂版104個地標。
無需 npm 安裝或編譯；使用 HTML、CSS、JavaScript。

## 本機開啟
1. 解壓縮。
2. 在包含 index.html 的資料夾開啟終端機，執行：
   python -m http.server 8000
   （macOS/Linux 可使用 python3 -m http.server 8000）
3. 用瀏覽器開啟 http://localhost:8000
請透過本機伺服器開啟；直接雙擊 HTML 可能無法載入 JSON。
也可以用 VS Code 的 Live Server。

## 檔案說明
- index.html：頁面骨架、導覽與彈出視窗
- style.css：配色、字體與手機/桌機版面
- app.js：每日行程、篩選、收藏、備註、日期調整、工具與匯入匯出
- data.json：104個地標及原始欄位；緯度/經度用於地圖導航
- original.csv：你上傳的修訂版清單
- manifest.webmanifest：加入手機主畫面的設定
- sw.js：本地頁面資源快取；修改後可更新快取名稱
- assets/icon.svg：網站圖示

## 修改與部署
可直接編輯上述檔案後重新整理。日程介紹與交通摘要位於 app.js；
地標資料位於 data.json。修改 original.csv 不會自動更新 data.json，
但也可在網站「旅途工具」載入新版CSV，效果僅存在當前瀏覽器。

部署到 GitHub Pages 等靜態網站服務時，將本資料夾內容置於發布根目錄。
PWA / Service Worker 需 HTTPS（本機 localhost 除外）。
此原始碼不包含 ChatGPT Sites 平台的登入系統；自行部署時請另設定存取權限。

## 個人紀錄
收藏、勾選、備註、日期調整及記帳使用瀏覽器 localStorage。
不會自動跨裝置或不同網址同步；可用「匯出個人紀錄」與「還原個人紀錄」搬移。
本包不含你在正式網站瀏覽器新增的個人紀錄。
Google導航、外部地圖及外部網站需要網路。
