# 詞彙表

本文件集中使用的每個術語，在此定義一次，並附上完整說明所在處。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 本程式庫中的所有文件 |

---

## 金鑰與密碼學

**Vault key（密保庫金鑰）** — 保護密保庫內容的單一 32 位元組對稱金鑰。它絕不離開
裝置，也絕不以未包裹形式儲存。[Cryptography §1](cryptography.md#1-金鑰層級)

**Wrapping key（包裹金鑰）** — 存放在裝置安全晶片或作業系統金鑰庫內、無法
匯出的金鑰。它加密（包裹）密保庫金鑰，使密保庫金鑰不必以可讀形式靜置。
[M2](milestones/m2-hardware-root-of-trust.md)

**Wrap record（包裹記錄）** — 密保庫金鑰的唯一持久副本：包裹後的金鑰，以及產生它的托管層級。
沒有包裹金鑰則毫無用處。

**Hardware-sealed（硬體密封）** — 由無法離開安全晶片的金鑰包裹，僅在使用者
存在後釋出。僅適用於 Windows、macOS、iOS、visionOS 與 Android。Linux 為 Planned；網頁不受支援。
[Cryptography §3](cryptography.md#3-金鑰託管層級)

**Sealed（密封）** — 在僅預期方可衍生之金鑰下經驗證加密。用於
機密與容器，不用於描述裝置。

**Content key（內容金鑰）** — 每個備份容器使用一次的隨機金鑰，在文件內包裹各記錄的
密文。使用後即抹除。

**Database key（資料庫金鑰）** — 僅自密保庫金鑰衍生、用以開啟加密關聯式儲存的金鑰。
它不是密保庫金鑰。[M3 §3.1](milestones/m3-encrypted-data-store.md#31-資料庫與金鑰)

**Purpose-derived key（用途衍生金鑰）** — 自密保庫金鑰為單一用途衍生的任一金鑰，
使其外泄不會外泄密保庫金鑰。

**Protected session（受保護工作階段）** — 在晶片支撐平台上可用的原生工作階段，
持有已釋出的密保庫金鑰並執行作業，使應用程式內沒有長期存留的明文金鑰。

**KDF (key derivation function)** — 將密碼刻意放慢轉成金鑰的函數。
本產品對備份使用記憶體困難型 KDF。[Cryptography §2](cryptography.md#2-原語)

**Nonce** — 每次加密使用一次的隨機值。在同一金鑰下重用對
經驗證加密是災難性的，因此每次加密都取得新的 nonce。

**Authenticated encryption（經驗證加密）** — 同時偵測篡改的加密，修改過的密文會
遭到拒絕，而非解密成亂碼。

**CSPRNG** — 作業系統的密碼學安全隨機產生器；此處金鑰
材料、nonce、權杖與工作階段 PIN 的唯一來源。

---

## 托管與存取

**Custody tier（托管層級）** — 裝置持有密保庫金鑰所達到的排序能力層級，從
晶片支撐的存在閘門到應用程式 PIN 包裹。裝置使用所能滿足的最高層級。
[Cryptography §3](cryptography.md#3-金鑰託管層級)

**User presence（使用者存在）** — 證明有人於裝置前：生物辨識、裝置憑證，或
在晶片內驗證的 PIN。釋出密保庫金鑰所需；背景程序無法提供。
[Cryptography §1](cryptography.md#1-金鑰層級)

**Application PIN（應用程式 PIN）** — 用以解鎖應用程式的裝置憑證。絕不傳輸、絕不作為
傳輸憑證使用，絕不以可讀形式儲存。

**Device credential（裝置憑證）** — 作業系統擁有的生物辨識或鎖定憑證，與
應用程式 PIN 不同。

---

## 記錄與儲存

**Record type（記錄類型）** — 具有自有儲存與自有備份金鑰的儲存項目類別：帳戶、
驗證器項目、通行金鑰、銀行卡（Planned）、加密貨幣記錄（Planned）。類型絕不共用清單。
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-導航與資訊架構)

**Passkey（通行金鑰）** — 儲存於加密密保庫內自有記錄集的 WebAuthn 憑證。私鑰為密文，
僅在使用者存在手勢後釋出以供簽名；可選的非機密連結可將其附於帳戶項目。
[M7](milestones/m7-passkeys.md)

**Account store（帳戶儲存）** — 保存登入項目的原始類別對項目模型。不含其他類型。

**Encrypted relational store（加密關聯式儲存）** — 取代整份文件
儲存的單一加密資料庫，支援逐筆寫入與儲存層強制約束。
[M3](milestones/m3-encrypted-data-store.md)

**Metadata（中繼資料）** — 類別名稱、標題、備註、計數。屬機密；在備份或
傳輸承載中如同機密一般密封。[Threat model §1](threat-model.md#1-資產)

**Wipeable buffer（可抹除緩衝區）** — 可清零的位元組緩衝區，用於每個解密後的機密而非
不可變字串，因此機密不必存留到垃圾回收或
傾印。[M1 §3.2](milestones/m1-secret-safe-vault.md#32-僅位元組級機密處理)

---

## 備份與傳輸

**Container（容器）** — 單一備份格式：版本標頭加上整份文件的一個經驗證密文。
同用於檔案備份與區域網路傳輸。
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-密封備份容器)

**Pairing token（配對權杖）** — 帶外交換以授權傳輸的高熵資料。絕不
經網路傳輸，因此無法在傳輸中被擷取。

**Session PIN（工作階段 PIN）** — 每次分享產生、顯示在傳送裝置上的低熵 PIN。它
證明接收方能看見傳送畫面；它絕不貢獻於工作階段金鑰。

**One-way sharing（單向分享）** — 接收方只能擷取的分享。由傳送方在整個工作階段拒絕
寫入路徑強制，而非靠接收方行為。

**No silent downgrade（不靜默降級）** — 拒絕舊對等方，而非提供較弱協定。沒有
後備路徑。

**One-shot delivery（一次性遞送）** — 傳輸承載提供一次後即不再公告。

**Merge（合併）** — 將收到的記錄併入本機密保庫：相同識別碼保留較新更新，
未知識別碼附加，未知記錄類型維持不變。

---

## 保證

**Claim identifier（聲明識別碼）** — 穩定標籤，如 `CRY-04` 或 `THR-09`，定義一次並可自
問卷或審查備註引用。[Assurance §7](assurance.md#7-traceability)

**Security property** — 關於可從實作外部檢查之行為的陳述，
包含其否定情況。

**Residual risk（殘餘風險）** — 設計後仍存留的曝險，記錄在案而非
隱含未言。[Threat model §5](threat-model.md#5-殘餘風險)

**Disclosure model（揭露模型）** — 這些文件公布與保留什麼的規則集，以及
原因。[documentation-set.md](documentation-set.md#披露模型)