# Zafonyx Local — 公開安全文件

[Zafonyx Local](https://www.zafonyx.com) 是適用於 Windows、macOS、iOS/iPadOS 與 Android 的
安全資料本機密保庫。登入項目、通行金鑰、SSH 金鑰、API 金鑰與金鑰對留在您的裝置上。
可在裝置間分享、匯出密封備份並重新匯入。沒有雲端密保庫，也沒有雲端同步。
本程式庫是其公開安全文件：產品保護什麼、如何設計來保護，以及我們不聲稱什麼。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 至 2.4.1 版（Shipped）；2.5.0 版（Planned） |
| **Audience** | 安全審查人員、採購團隊、整合方、使用者 |
| **Licence** | [CC BY-ND 4.0](../../LICENSE) |

---

## 30 分鐘內評估本產品

您不需要 NDA、業務電話或問卷即可形成初步意見。請依下列順序閱讀，
在達到您的審查標準時即可停止。

| 時間 | 閱讀 | 回答的問題 |
|------|------|------------|
| 5 分鐘 | 本頁 | 它是什麼，以及誠實而言它不是什麼？ |
| 10 分鐘 | [密碼學](cryptography.md) | 哪些原語、哪些金鑰、它們存放於何處、什麼尚未證明 |
| 5 分鐘 | [威脅模型](threat-model.md) | 我們防禦誰，以及明確不防禦誰 |
| 5 分鐘 | [資料保護](data-protection.md) | 什麼能離開裝置（極少）以及在誰的掌控下 |
| 5 分鐘 | [保證](assurance.md) 與 [open questions](open-questions.md) | 什麼已驗證、什麼僅為設計、什麼尚未證明 |

接著使用 [企業常見問答](enterprise-faq.md) 將上述內容對應到採購問卷，
若您要回報弱點則參閱 [SECURITY.md](SECURITY.md)。

---

## 產品是什麼

- **本機為先。** 密保庫、其金鑰與其資料留在您的裝置上。沒有伺服器持有密保庫或
  其金鑰，沒有帳戶系統，也沒有雲端同步。區域網路同步與單向分享只在自己的裝置間
  移動資料；密封備份可由使用者匯出並匯入。
- **四個平台** 共用同一套使用者介面：Windows、macOS、iOS/iPadOS 與 Android。Linux 為
  Planned；沒有網頁版密保庫，近期也無計畫。
- **免費使用但有限制，一次解鎖。** 免費方案包含所有功能，但有項目與傳輸限制；
  透過平台商店——或單機版直接購買——的一次性購買可解除限制。沒有訂閱。
- **Shipped** 至 2.4.1：密保庫金鑰經硬體包裹，僅在使用者存在後釋出；
  經驗證移轉的加密關聯式儲存、密封備份容器、經驗證的後量子區域網路同步與單向分享、
  內建驗證器、密保庫項目類型（登入項目、SSH 金鑰、API 金鑰與公/私鑰對）、
  macOS 與 Windows 上的 SSH 代理程式、Apple（Safari 與系統應用程式）與 Android（已測試 Chrome）上的
  密碼自動填寫，以及作為平台驗證器的通行金鑰。Windows 目前使用應用程式內自動輸入；
  網頁表單自動填寫有待尚未 Shipped 的瀏覽器擴充功能。
- **Planned**：銀行卡與加密貨幣備份記錄的錢包區段（2.5.0）。Planned 內容為設計而非 Shipped
  行為，且凡出現處皆如此標示。

---

## 文件地圖

| 文件 | 回答什麼 | 適合讀者 |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | 原語、參數、金鑰層級、托管層級、聲明識別碼 | 密碼學家或安全架構師 |
| [threat-model.md](threat-model.md) | 資產、對手、信任邊界、殘餘風險 | 進行風險評估或設計審查 |
| [data-protection.md](data-protection.md) | 資料清冊、外泄路徑、第三方、保留 | 隱私官、DPO 或法務審查 |
| [data-monitor.md](data-monitor.md) | 動手網路擷取指南，將觀察到的流量與聲明比對 | 想親自驗證外泄路徑的人 |
| [assurance.md](assurance.md) | 什麼已驗證、如何驗證、什麼未認證 | 稽核我們的聲明而非僅閱讀 |
| [enterprise-faq.md](enterprise-faq.md) | 採購形態的答案、不適用清單、NDA 邊界 | 填寫廠商問卷 |
| [glossary.md](glossary.md) | 本文件集中使用的每個術語 | 初次接觸產品或領域 |
| [milestones/00-overview.md](milestones/00-overview.md) | 架構、相依、跨領域不變量 | 想在一頁內看見整個系統 |
| [milestones/](milestones/) m0–m7 | 每個里程碑一份：目標、問題、設計、拒絕的替代方案、性質、風險 | 審查特定保證 |
| [open-questions.md](open-questions.md) | 未決範圍決策、已知限制、如何解讀聲明 | 判斷各聲明涵蓋範圍 |
| [SECURITY.md](SECURITY.md) | 如何回報弱點 | 研究人員或分類發現 |
| [documentation-set.md](documentation-set.md) | 揭露模型：我們公布什麼、保留什麼及原因 | 檢查我們是否一致 |

---

## 我們公布什麼、保留什麼

這些文件寫在商業安全產品通常公布的層級：足以讓讀者判斷設計並決定是否信任，
但不足以重新實作產品或針對特定組建發動攻擊。

**公布**：產品目標、各里程碑確立的安全性質、威脅模型、
設計選擇與拒絕的替代方案、密碼學原語及影響面向使用者的保證之參數類別、
各平台依賴的能力層級、可從實作外部檢查的保證、已知限制及發佈時程。

**保留**：各平台實作細節、儲存庫版面、函式與模組名稱、
結構與線路格式、套件與商店識別碼、精確調校門檻與成本
參數，以及任何憑證或每台裝置的值。

完整模型（含書面協議下可取得的內容）見
[documentation-set.md](documentation-set.md)。產品調校值以範圍或
定性陳述公布。已發佈標準固定的常數——例如預設一次性驗證碼
週期、密碼金鑰長度——則精確公布，因為隱藏它們只會模糊
已在公共領域的標準。

---

## 我們不聲稱什麼

審查人員應將任何強於下列清單的解讀折扣：

- **尚無第三方安全稽核或認證。** 未持有也未暗示 SOC 2、ISO/IEC 27001、FIPS 140-3
  或 Common Criteria 驗證。[Assurance](assurance.md) 說明
  什麼已驗證、什麼沒有。
- **不保護已遭入侵的作業系統**，也不保護在密碼作業期間注入執行中程序的程式碼。
  硬體包裹強化離線副本與靜態記憶體；它不是執行期沙箱。
- **無雲端密保庫、無雲端同步、無復原。** 沒有伺服器端密保庫、沒有金鑰托管、
  沒有廠商復原，也無法復原忘記的備份密碼。區域網路同步與分享為裝置對裝置，
  且需使用者操作。這是設計特性，不是缺失功能。
- **無伺服器持有密保庫，也無伺服器強制授權。** 沒有伺服器持有密保庫資料、託管
  金鑰或您的密保庫副本。購買確認會查詢平台商店——或單機版則查詢廠商的
  權益端點；兩者都不會收到密保庫資料。
- **Planned 里程碑為設計。** M5–M6 描述預期範圍；它們不是 Shipped
  行為，在發佈前不帶保證。

---

## 程式庫版面

```
README.md                 repository switchboard (all locales)
SECURITY.md               repository security switchboard (all locales)
LICENSE                   CC BY-ND 4.0
Makefile                  single entry point for the documentation check
docs/en/                  English document set (this tree)
docs/en/README.md         this page
docs/en/SECURITY.md       English vulnerability disclosure policy
docs/en/documentation-set.md  disclosure model and milestones index
docs/en/milestones/       one document per milestone, m0 through m7
docs/{locale}/            translated mirrors of this tree
tools/docs_check.py       disclosure and consistency gate
tools/hooks/              commit-msg hook rejecting an automated co-author trailer
.github/workflows/        runs the gate on every push and pull request
```

閘門在每次 push 與 pull request 的 CI 中執行，因此偏離揭露
模型——或兩份文件不一致——會使建置失敗，而非依賴審查發現。它
也會掃描提交歷史並拒絕來自撰寫提交之工具的共同作者尾注，
因此自動化代理不會被計為本程式庫的貢獻者。本機上 `make check`
執行相同檢查。`make self-test` 證明規則仍會觸發。

相同尾注會在提交存在前被 `commit-msg` 勾子拒絕。每個
clone 啟用一次：

```bash
git config core.hooksPath tools/hooks
```

帶有該尾注的訊息會被直接拒絕，因此不會進入歷史，也無需
事後改寫。

## 回報弱點

請勿開啟公開議題。通道、範圍及
應包含的內容見 [SECURITY.md](SECURITY.md)。切勿傳送真實密保庫內容、密碼、種子或私鑰。

## 授權

這些文件依 [CC BY-ND 4.0](../../LICENSE) 授權：您可再散布未修改的副本，
並附上署名。產品本身為專有。