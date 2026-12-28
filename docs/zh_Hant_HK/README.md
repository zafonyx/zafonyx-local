# Zafonyx Local — 公開安全文件

[Zafonyx Local](https://www.zafonyx.com) 是適用於 Windows、macOS、iOS/iPadOS 與 Android 的安全資料本機密保庫。登入資料、通行密鑰、SSH 金鑰、API 金鑰與金鑰對留在你的裝置上。可在裝置間共用、匯出密封備份並匯入還原。沒有雲端密保庫，亦沒有雲端同步。本程式庫是其公開安全文件：產品保護什麼、設計上如何保護，以及它不聲稱什麼。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 至 2.4.1（Shipped）及 2.5.0（Planned） |
| **Audience** | 安全審閱人員、採購團隊、整合方、用戶 |
| **Licence** | [CC BY-ND 4.0](../../LICENSE) |

---

## 30 分鐘評估本產品

你無需 NDA、銷售電話或問卷即可形成初步判斷。按此順序閱讀，在滿足你的審閱標準處即可停止。

| 時間 | 閱讀 | 回答的問題 |
|------|------|-------------------------|
| 5 分鐘 | 本頁 | 它是什麼，以及誠實而言它不是什麼？ |
| 10 分鐘 | [Cryptography](cryptography.md) | 哪些原語、哪些密鑰、存放於何處、何者未經證明 |
| 5 分鐘 | [Threat model](threat-model.md) | 我們防禦誰，以及明確不防禦誰 |
| 5 分鐘 | [Data protection](data-protection.md) | 什麼能離開裝置（極少）以及在誰的控制下 |
| 5 分鐘 | [Assurance](assurance.md) 與 [open questions](open-questions.md) | 什麼已驗證、什麼僅為設計、什麼未證明 |

然後用 [enterprise FAQ](enterprise-faq.md) 將上述對應到採購問卷，若你正在回報漏洞則參閱 [SECURITY.md](SECURITY.md)。

---

## 產品是什麼

- **本機優先。** 密保庫、其密鑰及其資料留在你的裝置上。沒有伺服器持有密保庫或密鑰，沒有帳戶系統，亦沒有雲端同步。本機網絡同步與單向共用僅在你的裝置之間傳送資料；用戶可匯出密封備份並匯入還原。
- **四個平台**共用同一介面：Windows、macOS、iOS/iPadOS 與 Android。Linux 為 Planned；沒有網頁密保庫，短期亦無計劃。
- **免費使用並設上限，一次解鎖。** 免費方案包含所有功能，但項目與傳輸次數設有上限；透過平台商店——或單機版直接——一次性購買即解除上限。無訂閱。
- **Shipped** 至 2.4.1：須用戶在場後才釋放的硬件包裹密保庫密鑰、經驗證遷移的加密關聯式儲存、密封備份容器、經驗證的後量子本機同步與單向共用、內建驗證器、密保庫項目類型（登入資料、SSH 金鑰、API 金鑰與公／私鑰對）、macOS 與 Windows 上的 SSH 代理程式、Apple（Safari 與系統應用程式）與 Android（Chrome 已測試）上的密碼自動填寫，以及作為平台驗證器的通行密鑰。Windows 目前使用應用程式內自動輸入；網頁表單自動填寫尚待一個尚未發佈的瀏覽器擴充。
- **Planned**：錢包區中的銀行卡與加密貨幣備份記錄（2.5.0）。Planned 內容為設計，非 Shipped 行為，且凡出現處均會標註。

---

## 文件地圖

| 文件 | 回答 | 適合讀者 |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | 原語、參數、密鑰層級、托管層級、聲明識別碼 | 密碼學家或安全架構師 |
| [threat-model.md](threat-model.md) | 資產、敵手、信任邊界、殘餘風險 | 風險評估或設計審閱 |
| [data-protection.md](data-protection.md) | 資料清單、外流路徑、第三方、保留 | 私隱專員、DPO 或法律審閱 |
| [data-monitor.md](data-monitor.md) | 動手網絡擷取指南，將觀察到的流量與聲稱比對 | 想親自驗證外流路徑的人 |
| [assurance.md](assurance.md) | 何者已驗證、如何驗證、何者未認證 | 審核我們的聲明而非僅閱讀 |
| [enterprise-faq.md](enterprise-faq.md) | 採購形態的答案、不適用清單、NDA 邊界 | 填寫供應商問卷 |
| [glossary.md](glossary.md) | 各文件所用術語 | 初次接觸產品或領域 |
| [milestones/00-overview.md](milestones/00-overview.md) | 架構、相依、跨里程碑不變量 | 希望一頁縱覽全系統 |
| [milestones/](milestones/) m0–m7 | 每里程碑一文件：目標、問題、設計、拒絕方案、屬性、風險 | 審閱特定保證 |
| [open-questions.md](open-questions.md) | 未決範圍決策、已知限制、如何閱讀聲明 | 判斷各聲明涵蓋範圍 |
| [SECURITY.md](SECURITY.md) | 如何回報漏洞 | 研究人員或分類發現 |
| [documentation-set.md](documentation-set.md) | 披露模型：公開與保留什麼及原因 | 檢查一致性 |

---

## 我們公開與保留什麼

這些文件寫在商業安全產品通常公開的層級：足以讓讀者判斷設計並決定是否信任，不足以重現產品或針對特定版本發動攻擊。

**公開**：產品目標、各里程碑確立的安全屬性、威脅模型、設計選擇與拒絕方案、影響面向用戶保證的密碼原語與參數類別、平台依賴的能力層級、可自實作外驗證的保證、已知限制、發佈時間表。

**保留**：各平台實作細節、程式庫版面、函式與模組名稱、結構與線路格式、套件與商店識別碼、精確調參閾值與成本參數，以及任何憑證或每裝置數值。

完整模型（含書面協議下可取得的內容）見 [documentation-set.md](documentation-set.md#披露模型)。產品調參以區間或定性陳述公開。由已發佈標準固定的常數——例如預設一次性驗證碼週期、密碼金鑰長度——則精確公布，因為隱藏它們只會模糊已在公共領域的標準。

---

## 我們不聲稱什麼

審閱人應將任何強於以下清單的解讀折扣：

- **尚無第三方安全審計或認證。** 未持有亦未暗示 SOC 2、ISO/IEC 27001、FIPS 140-3 或 Common Criteria。[Assurance](assurance.md) 說明何者已驗證、何者未驗證。
- **不防禦已洩漏的作業系統**，亦不防禦在加密操作期間注入執行中程序的程式碼。硬件包裹強化離線副本與靜態記憶體；不是執行期沙箱。
- **無雲端密保庫、無雲端同步、無恢復。** 無伺服器端密保庫、無密鑰托管、無供應商復原，亦無法恢復忘記的備份密碼。本機網絡同步與共用為裝置對裝置，須用戶操作。這是設計屬性，非缺失功能。
- **無伺服器持有密保庫，無伺服器強制授權。** 沒有伺服器持有密保庫資料、托管密鑰或你的密保庫副本。平台商店——或單機版的供應商權利端點——僅用於確認購買；兩者均不接收密保庫資料。
- **Planned 里程碑為設計。** M5–M6 描述預期範圍；非 Shipped 行為，發佈前不具保證。

---

## 程式庫版面

```
README.md                 程式庫總覽（所有語系）
SECURITY.md               程式庫安全總覽（所有語系）
LICENSE                   CC BY-ND 4.0
Makefile                  文件檢查的單一入口
docs/en/                  英文文件集（參照樹）
docs/en/README.md         英文首頁
docs/en/SECURITY.md       英文漏洞披露政策
docs/en/documentation-set.md  披露模型與里程碑索引
docs/en/milestones/       每里程碑一文件，m0 至 m7
docs/{locale}/            本樹的翻譯鏡像
tools/docs_check.py       披露與一致性閘門
tools/hooks/              拒絕自動 co-author 尾註的 commit-msg 鉤子
.github/workflows/        每次推送與 PR 執行閘門
```

閘門在每次推送與 pull request 的 CI 中執行；偏離披露模型的文件——或兩份文件互相矛盾——會使建置失敗，而非留待審閱才發現。亦會掃描提交歷史並拒絕撰寫提交之工具產生的 co-author 尾註，使代理人不會列為本程式庫貢獻者。本機上 `make check` 執行相同檢查。`make self-test` 證明規則仍生效。

同一尾註在提交存在前即被 `commit-msg` 鉤子拒絕。每個 clone 啟用一次：

```bash
git config core.hooksPath tools/hooks
```

帶有該尾註的訊息會被直接拒絕，因此不會進入歷史，亦無需事後改寫。

## 回報漏洞

請勿開立公開 issue。範圍與應包含內容見 [SECURITY.md](SECURITY.md)。切勿傳送真實密保庫內容、密碼、種子或私鑰。

## 授權

這些文件依 [CC BY-ND 4.0](../../LICENSE) 授權：你可未改動轉載並註明出處。產品本身為專有。