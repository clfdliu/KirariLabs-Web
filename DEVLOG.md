# 開發日誌

## 2026-12-14 — 公開網站初稿

- 建立品牌首頁與 FoodReviewManager 獨立產品資料夾，含產品首頁、隱私權政策及樣式，另附維護 README。
- 原因：提供 Google OAuth Branding 所需的產品與隱私權資訊，維持原始程式碼專案私人可見性。
- 隱私權政策依既有 FoodReviewManager 主線的 README、manifest、本機儲存與 Sheets 整合程式撰寫。
- 驗證：本地檔案結構、HTML 內部連結及樣式引用檢查。已確認使用者建立的遠端 Repository 為公開，預設分支 main；Pages 尚未啟用，公開 HTTP 網址及 Google OAuth Branding 尚未驗證。
- 待確認：Google OAuth 支援信箱、正式發布／驗證需求。未更動現有私人 Repository 或 Google Cloud 設定。

## 2026-12-14 — FoodReviewManager 隱私權政策更新
- 說明新版 drive.file 最小檔案權限、Drive 搜尋、Metadata 完成旗標及本人歷史評論暫存與篩選；更新重新安裝的資料取用說明。
- 僅修改政策文件，與新版 Extension PR 配套；未部署或驗證真實授權。
