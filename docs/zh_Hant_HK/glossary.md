# 詞彙表

各文件所用術語，在此定義一次，並附完整說明所在處。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 本程式庫所有文件 |

---

## 密鑰與密碼學

**Vault key** — 保護密保庫內容的單一 32 位元組對稱密鑰。永不離開裝置，不以未包裹形式儲存。[Cryptography §1](cryptography.md#1-密鑰層級)

**Wrapping key** — 存於裝置安全晶片或作業系統金鑰庫內、無法匯出的密鑰。它加密（包裹）密保庫密鑰，使密保庫密鑰無需以可讀形式靜態存放。
[M2](milestones/m2-hardware-root-of-trust.md)

**Wrap record** — 密保庫密鑰的唯一持久副本：包裹後的密鑰，以及產生它的托管層級。沒有包裹密鑰則無用。

**Hardware-sealed** — 由無法離開安全晶片的密鑰包裹，僅在用戶在場後釋放。僅適用 Windows、macOS、iOS、visionOS 與 Android。Linux 為 Planned；不支援網頁。
[Cryptography §3](cryptography.md#3-密鑰托管層級)

**Sealed** — 在僅預期方可衍生之密鑰下的經驗證加密。用於秘密與容器，非描述裝置。

**Content key** — 每個備份容器使用一次的隨機密鑰，包裹文件內各記錄的密文。使用後清除。

**Database key** — 僅為開啟加密關聯式儲存而自密保庫密鑰衍生的密鑰。它不是密保庫密鑰。[M3 §3.1](milestones/m3-encrypted-data-store.md#31-資料庫與密鑰)

**Purpose-derived key** — 自密保庫密鑰僅為單一用途衍生的任何密鑰，使其外洩不會暴露密保庫密鑰。

**Protected session** — 在具晶片支撐平台上可用的原生工作階段，持有已釋放的密保庫密鑰並執行操作，使無長期明文密鑰留在應用程式中。

**KDF (key derivation function)** — 刻意放慢、將密碼轉為密鑰的函式。本產品對備份使用記憶體密集型者。[Cryptography §2](cryptography.md#2-原語)

**Nonce** — 每次加密使用一次的隨機值。在同一密鑰下重複使用對經驗證加密是災難性的，故每次加密使用新 nonce。

**Authenticated encryption** — 同時偵測篡改的加密；修改後的密文會被拒絕而非解密成垃圾。

**CSPRNG** — 作業系統的密碼學安全隨機產生器；此處密鑰材料、nonce、令牌與工作階段 PIN 的唯一來源。

---

## 托管與存取

**Custody tier** — 裝置對持有密保庫密鑰所能達到的排序能力層級，自晶片支撐的在場閘門至應用程式 PIN 包裹。裝置使用它能滿足的最高層級。[Cryptography §3](cryptography.md#3-密鑰托管層級)

**User presence** — 證明有人在裝置前：生物識別、裝置憑證，或在晶片內驗證的 PIN。釋放密保庫密鑰所需；背景程序無法提供。[Cryptography §1](cryptography.md#1-密鑰層級)

**Application PIN** — 解鎖應用程式的裝置憑證。永不傳輸、不用作傳輸憑證、不以可讀形式儲存。

**Device credential** — 作業系統擁有的生物識別或鎖定憑證，與應用程式 PIN 不同。

---

## 記錄與儲存

**Record type** — 具自有儲存與備份金鑰的儲存項目類別：帳戶、驗證器項目、通行密鑰、銀行卡（Planned）、加密貨幣記錄（Planned）。類型不共用清單。
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-導覽與資訊架構)

**Passkey** — 存於加密密保庫內自有記錄集的 WebAuthn 憑據。私鑰為密文，僅在用戶在場手勢後為簽署而釋放；可選非保密連結將其附加至帳戶項目。[M7](milestones/m7-passkeys.md)

**Account store** — 原本「類別對項目」模型，僅存放登入。不含其他類型。

**Encrypted relational store** — 取代整份文件儲存的單一加密資料庫，支援逐筆寫入與儲存層強制約束。
[M3](milestones/m3-encrypted-data-store.md)

**Metadata** — 類別名、標題、備註、計數。屬保密資料；在備份或傳輸承載中與秘密同等密封。[Threat model §1](threat-model.md#1-資產)

**Wipeable buffer** — 可歸零的位元組緩衝區，用於每個解密後的秘密而非不可變字串，使秘密無需留存至垃圾回收或崩潰傾印。[M1 §3.2](milestones/m1-secret-safe-vault.md#32-僅位元組秘密處理)

---

## 備份與傳輸

**Container** — 單一備份格式：版本化標頭加上整份文件的一份經驗證密文。檔案備份與 LAN 傳輸共用。
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-密封備份容器)

**Pairing token** — 帶外交換以授權傳輸的高熵資料。永不經網絡傳輸，故飛行中無法擷取。

**Session PIN** — 每次共用產生、顯示於發送裝置的低熵 PIN。證明接收方能看見發送畫面；永不參與工作階段密鑰。

**One-way sharing** — 接收方僅能擷取的共用。由發送方在整個工作階段拒絕寫入路徑強制，而非靠接收方行為。

**No silent downgrade** — 拒絕舊對等方而非提供較弱協議。無後備路徑。

**One-shot delivery** — 傳輸承載服務一次後不再廣告。

**Merge** — 將收到的記錄併入本機密保庫：相同識別碼保留較新更新，未知識別碼附加，未知記錄類型不變。

---

## 保證

**Claim identifier** — 穩定標籤如 `CRY-04` 或 `THR-09`，定義一次、可自問卷或審閱註記引用。[Assurance §7](assurance.md#7-可追溯性)

**Security property** — 關於可自實作外檢查之行為的陳述，含否定情況。

**Residual risk** — 設計後仍殘留的暴露，記錄在案而非隱含。[Threat model §5](threat-model.md#5-殘餘風險)

**Disclosure model** — 規範這些文件公開與保留內容及原因的規則集。[documentation-set.md](documentation-set.md#披露模型)