# Zafonyx Local — 文件集

**Zafonyx Local**（安全資料的本機密保庫）的公開技術文件。登入資料、通行密鑰、SSH 金鑰、API 金鑰與金鑰對留在用戶的裝置上；同步與單向共用在本機網絡上運行，備份匯出與匯入傳送密封容器。本文件集描述產品已達成的安全架構、目標提供的保證，以及尚餘里程碑。

| | |
|---|---|
| **Document status** | Public |
| **Covers** | 2.0 至 2.4.1（Shipped）及 2.5.0（Planned） |
| **Audience** | 用戶、安全審閱人員、整合方、潛在客戶 |
| **Not** | 實作指南、審計報告，或取代你自己的威脅評估 |

初次閱讀？從[語系首頁](README.md)的 30 分鐘評估路徑開始，或閱讀 [00-overview](milestones/00-overview.md) 一頁縱覽架構。

---

## 文件集

| 文件 | 涵蓋內容 |
|----------|----------------|
| [cryptography](cryptography.md) | 原語、密鑰層級、托管層級、參數政策、未聲稱事項 |
| [threat-model](threat-model.md) | 資產、敵手、信任邊界、STRIDE 摘要、殘餘風險 |
| [data-protection](data-protection.md) | 資料清單、外流路徑、第三方、保留、刪除 |
| [assurance](assurance.md) | 何者已驗證、如何驗證、何者未認證、NDA 下證據 |
| [data-monitor](data-monitor.md) | 在 macOS 與 Windows 上手動觀察應用程式自身網絡流量並與聲稱比對的步驟 |
| [enterprise-faq](enterprise-faq.md) | 採購形態答案、不適用清單、NDA 邊界 |
| [glossary](glossary.md) | 各處術語，在此定義一次 |
| [open-questions](open-questions.md) | 未決範圍決策、已知限制、如何閱讀聲明 |
| [milestones/00-overview](milestones/00-overview.md) | 架構、相依、跨里程碑不變量 |
| [milestones/](milestones/) m0–m7 | 每里程碑一文件 |

其中三份是商業審閱者通常最先需要的頂層答案：**cryptography**（設計是否合理）、**data-protection**（什麼離開裝置）、**assurance**（誰檢查過，以及有人回報缺陷時如何處理）。

---

## 披露模型

這些文件遵循商業安全產品對公開材料常用的披露層級：足以讓能使讀者、審閱者或潛在客戶判斷設計，不足以撰寫軟件或針對特定版本攻擊。

**公開**

- 產品目標，以及各里程碑確立的安全屬性。
- 威脅模型、所選設計與拒絕方案。
- 影響面向用戶保證的密碼原語與參數。
- 各平台依賴的硬件或作業系統能力類別（能力層級）。
- 可自實作外驗證的保證。
- 已知限制與殘餘風險。
- 發佈時間表與里程碑相依。

**保留**

- 各平台實作細節：API 選擇、呼叫順序、模組與類別結構、原生橋接。
- 程式庫版面、檔案路徑、函式名稱、測試路徑。
- 資料庫結構描述、表與欄定義、索引設計。
- 持久化儲存鍵名、作業系統金鑰庫項目名、組態鍵。
- 線路格式：欄位名、位元組版面、關聯資料字串、端點路徑、狀態碼。
- 套件識別碼、商店產品識別碼、簽署組態、環境端點。
- 成本參數、逾時、重試預算、大小限制的精確調參值。
- 任何憑證、秘密或每裝置數值。

**兩者界線**

- **標準常數精確公開。** 預設一次性驗證碼週期、密碼金鑰長度、標籤長度——由已發佈標準固定，隱藏只會模糊公共領域已有之物。
- **產品調參以區間或定性陳述公開。**「有限次數失敗觸發冷卻」可公開；數字不公開。讀者可判斷行為而無須取得精確攻擊預算。
- **能力，非組態。**「依賴裝置安全晶片，手勢後釋放」可公開；API、項目名、呼叫順序不公開。
- **對任一句子的測試**：描述的是*保證什麼*，還是*如何建構*？是否有助讀者鎖定特定版本？是否點名內部產物、文件或人員？任一句不符合即改寫或刪除。

**依請求**

更深實作材料不公開。若合作確實需要，僅在書面協議下分享，且永不進入公開程式庫——見
[assurance §6](assurance.md#6-nda-下的證據)。

**安全回報**

若你認為發現漏洞，請透過 [SECURITY.md](SECURITY.md) 中的私人渠道回報。請勿開立公開 issue。包含受影響平台與版本，切勿包含真實密保庫內容。

---

## 里程碑

| # | 里程碑 | 版本 | Status | 主題 |
|---|-----------|---------|--------|-------|
| M0 | [Foundation and product shell](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | 跨平台應用程式、本機密保庫、一次性商店解鎖 |
| M1 | [Secret-safe vault](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | 驗證器碼、可清除秘密、剪貼簿衛生 |
| M2 | [Hardware root of trust](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped on four platforms | 須在場、硬件包裹的密保庫密鑰 |
| M3 | [Encrypted data store](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | 經驗證遷移的加密關聯式儲存 |
| M4 | [Zero-trust transfer](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | 密封備份容器、單向共用、後量子配對 |
| M5 | [Wallet: bank cards](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | 帳戶／錢包／證券分離、銀行卡記錄 |
| M6 | [Wallet: cryptocurrency](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | 僅儲存的加密貨幣備份記錄 |
| M7 | [Passkeys](milestones/m7-passkeys.md) | 2.4.0 | Shipped | 通行密鑰儲存與平台驗證器 |

各聲明限制見 [open-questions.md](open-questions.md)。

## Status legend

| Status | Meaning |
|--------|---------|
| Shipped | 已發佈版本可用 |
| In progress | 部分可用；非所有支援平台均完成 |
| Planned | 設計存在，實作尚未開始 |

## 基本規則

1. **Security properties are invariants, not features.** [00-overview](milestones/00-overview.md#3-跨里程碑不變量) 中的規則適用於每個里程碑。削弱任一項需有明確決策記錄。
2. **秘密是位元組，非文字。** 解密後的秘密不以不可變字串類型持有；存於恰有一個擁有者的可清除緩衝區。
3. **無靜默降級。** 版本與協議閘門拒絕舊對等方，而非退回較弱路徑。
4. **元資料即資料。** 類別名、項目標題與備註與旁邊的秘密同等保密。
5. **記錄類型互相隔離。** 密保庫項目類型（登入、SSH 金鑰、API 金鑰、公／私鑰對）共用密保庫項目儲存，但各自保有欄位集；驗證器項目、通行密鑰、銀行卡與加密貨幣備份不與它們共用清單或結構描述。
6. **聲明有範圍。** 此處保證涵蓋靜態資料與網絡傳輸。不聲稱在已洩漏作業系統或即時注入程序下仍可存活。

## 慣例

- 「Vault key」指保護密保庫內容的 32 位元組對稱密鑰。
- 「Sealed」指在僅預期方可衍生之密鑰下的經驗證加密。
- 「Hardware-sealed」指密保庫密鑰由無法自安全晶片或作業系統金鑰庫匯出的密鑰包裹，且釋放須用戶在場。
- 「Vault entry type」指登入、SSH 金鑰、API 金鑰或公／私鑰對。每種類型只顯示其所需欄位；只有登入項目會由密碼自動填寫與快速搜尋提供。
- 版本號指公開應用程式版本。
- 聲明識別碼（`CRY-nn`、`THR-nn`、`DAT-nn`、`ASR-nn`）定義一次、可引用。CI 驗證無懸空引用。