# KirariLabs-Web

Kirari Labs 的公開產品網站。僅存放可公開的產品說明及隱私權政策，不包含應用程式原始碼、使用者資料、憑證或私人開發文件。

## 目錄

```text
KirariLabs-Web/
├── index.html
├── README.md
├── DEVLOG.md
└── FoodReviewManager/
    ├── index.html
    ├── privacy.html
    └── style.css
```

每個產品使用獨立資料夾。產品功能或資料用途變更時，檢查並同步更新該產品的介紹、隱私權政策及日期；新增產品時再建立相應資料夾。每次修改記錄 DEVLOG.md，後續修改採分支及 PR 審查。

## GitHub Pages

首次初始化公開 Repository 後，在 Settings → Pages → Build and deployment 選擇 Deploy from a branch、main、/(root)。待部署成功後確認下列網址可以未登入存取。

- 品牌首頁：https://clfdliu.github.io/KirariLabs-Web/
- 產品首頁：https://clfdliu.github.io/KirariLabs-Web/FoodReviewManager/
- 隱私權政策：https://clfdliu.github.io/KirariLabs-Web/FoodReviewManager/privacy.html

Google OAuth Branding 使用產品首頁及隱私權政策頁，不使用品牌首頁取代產品首頁。Authorized domain 候選為 clfdliu.github.io，須以 Google Console 實際接受與驗證結果為準。發布前確認 Google Auth Platform 的支援信箱及政策內容；正式 OAuth 驗證如另需服務條款或網域所有權驗證，另行確認範圍。
