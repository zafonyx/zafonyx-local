# 密碼學

Zafonyx Local 的密碼設計：哪些原語保護什麼、密鑰存放何處、釋放條件，以及設計中哪些部分未經證明。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 至 2.4.1（Shipped）；錢包記錄重用相同原語 |
| **Claim identifiers** | `CRY-nn`，見 [enterprise FAQ](enterprise-faq.md) 與 [assurance](assurance.md) |
| **Reviewed against** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

此處聲明關於**靜態資料與裝置間傳輸中的資料**。非執行期沙箱聲稱。聲明有限制時，同一節會載明。

---

## 1. 密鑰層級

單一 32 位元組密保庫密鑰保護密保庫。其餘皆為包裹或為單一用途自其衍生的密鑰。

```
user presence (biometric / device gesture)   or   application PIN
        │
        ▼
wrapping key inside the platform security boundary (non-exportable)
        │
        ▼
wrapped vault key  ──►  vault key (32 bytes, only in memory, only after presence)
                              ├── per-secret authenticated encryption
                              │     passwords · authenticator secrets
                              │     passkey private keys · SSH private keys
                              │     API key secrets · key-pair private keys
                              │     card secrets · crypto recovery material
                              └── purpose-derived keys
                                      ├── database key
                                      └── local Autofill copy key (Apple)
```

| 密鑰 | 大小 | 存放處 | 生命週期 | 保護對象 |
|-----|------|----------------|----------|----------|
| Vault key | 32 bytes | 永不未包裹靜態 | 在場後的程序生命週期 | 每條秘密記錄 |
| Wrapping key | 平台定義 | 安全晶片或 OS 金鑰庫內，不可匯出 | 裝置生命週期 | 密保庫密鑰 |
| Wrap record | 含包裹後密保庫密鑰 | 磁碟上 | 裝置生命週期 | 單獨無用；無包裹密鑰則無法使用 |
| Database key | 自密保庫密鑰衍生 | 不靜態存放 | 每次開啟儲存 | 關聯式儲存 |
| Backup content key | 每備份隨機 | 不靜態存放 | 一個容器後清除 | 備份文件 |
| Passphrase wrapping key | KDF 衍生 | 不寫入 | 開啟一個容器 | 備份內容密鑰 |
| Session direction keys | 每傳輸衍生 | 不靜態存放 | 一個傳輸工作階段 | 傳輸一個方向 |
| Per-secret nonce | 每次加密隨機 | 存於密文旁 | 每份密文 | 僅 nonce 唯一性 |

**`CRY-01`** 密保庫密鑰永不離開裝置、不以未包裹形式儲存。僅包裹記錄靜態存在。

**`CRY-02`** 密保庫密文格式跨版本穩定。托管變更改寫包裹記錄而非密保庫內容，故變更 PIN 或托管層級永不重新加密項目。

**`CRY-03`** 資料庫密鑰不是密保庫密鑰。僅為此用途自密保庫密鑰衍生，故一個衍生密鑰外洩不暴露密保庫密鑰。見
[M3 §3.1](milestones/m3-encrypted-data-store.md#31-資料庫與密鑰)。

---

## 2. 原語

| 用途 | 原語 | 參數類別 | 標準 | 聲明 |
|---------|-----------|-----------------|----------|-------|
| 靜態秘密加密 | AES-256-GCM | 256-bit key, 96-bit nonce, 128-bit tag | FIPS 197, SP 800-38D | `CRY-04` |
| 備份密碼拉伸 | Argon2id | 記憶體密集型；參數隨容器並在使用前邊界檢查 | RFC 9106 | `CRY-05` |
| 傳輸密鑰協商 | ML-KEM-768 | 後量子 KEM，每工作階段臨時 | FIPS 203 | `CRY-06` |
| 工作階段傳輸密封 | 每方向密鑰的經驗證加密 | 每工作階段每方向一密鑰 | — | `CRY-07` |
| 一次性碼 | TOTP | SHA-1, SHA-256, SHA-512；標準位數與週期 | RFC 6238 | `CRY-08` |
| 完整性雜湊 | SHA-2 family | 256-bit 及以上 | FIPS 180-4 | `CRY-09` |
| 通行密鑰簽名 | P-256 COSE 密鑰上的 ES256 | WebAuthn 憑證密鑰 | WebAuthn L2, RFC 9052 | `CRY-10` |
| 加密關聯式儲存 | 以資料庫密鑰加密的 SQLCipher over SQLite | 建置拒絕開啟未加密儲存 | — | `CRY-11` |
| 隨機性 | OS CSPRNG | 每個密鑰、nonce、令牌、工作階段 PIN | — | `CRY-12` |

**`CRY-04`** 每條秘密記錄——包括登入密碼、驗證器秘密、通行密鑰私鑰、SSH 私鑰、API 金鑰秘密與金鑰對的私鑰——在密保庫密鑰下以新隨機 nonce 單獨經驗證加密。同一密鑰下 nonce 永不重用。

**`CRY-05`** 備份密碼以記憶體密集型 KDF 拉伸；宣告參數自容器讀取並在 KDF 運行前邊界檢查， crafted 檔案無法耗盡裝置記憶體。

**`CRY-06`** 傳輸工作階段使用臨時後量子 KEM，錄製的工作階段無法日後被量子敵手開啟，單一工作階段不暴露長期密鑰。

**`CRY-07`** 傳輸工作階段每方向自有密鑰。雙方拒絕重放或工作階段外訊息。

**`CRY-08`** 一次性碼遵循 RFC 6238。匯入時保留每記錄參數，產生的碼與來源應用程式一致。

**`CRY-09`** 完整性雜湊使用 256 位元及以上 SHA-2。完整性決策不用 MD5 或 SHA-1。

**`CRY-10`** 通行密鑰簽名使用 P-256 COSE 密鑰上的 ES256 及維護中的函式庫，非手寫原語。註冊使用 none 證明。要求證明的依賴方不受支援。Shipped 於 2.4.0。

**`CRY-11`** 關聯式儲存在用途衍生的資料庫密鑰下加密。無法確認加密層啟用的建置拒絕開啟儲存，而非寫入未加密密保庫。

**`CRY-12`** 所有密鑰材料、nonce、配對令牌與工作階段 PIN 來自作業系統 CSPRNG。安全相關用途不用應用程式層 PRNG。

已發佈標準固定的參數上列精確值，因隱藏只會模糊公共領域標準。產品調參——重試次數、冷卻、KDF 成本、逾時——以區間或定性陳述公開；政策與理由見 [documentation-set.md](documentation-set.md#披露模型)。

---

## 3. 密鑰托管層級

產品以**能力層級**為目標，使用裝置能滿足的最高層級。執行時偵測，永不取自用戶可設旗標。回報有晶片但無法完成操作的裝置視為無晶片。

| 層級 | 托管 | 釋放密鑰條件 | 複製應用程式資料夾 |
|------|---------|-----------------------|------------------------|
| A | 裝置安全晶片 | OS 生物識別或裝置憑證 | 無法解包 |
| B | 裝置安全晶片 | 裝置憑證提示 | 無法解包 |
| C | 裝置安全晶片 | 晶片內驗證的應用程式 PIN | 無法解包；晶片強制重試上限 |
| D | OS 金鑰庫，無晶片 | OS 手勢 | 無法靜默解包；整個用戶設定檔複製時較弱 |
| E | 自應用程式 PIN 的記憶體密集型包裹 | 應用程式 PIN | 可離線攻擊；僅在上述皆不可用時使用 |

**平台涵蓋**

| 平台 | 最佳可用層級 |
|----------|---------------------|
| Windows | 有則用 TPM 2.0 與 Windows Hello（A/B/C），否則 OS 金鑰庫（D），PIN 包裹為底線（E） |
| macOS, iOS | Secure Enclave，裝置憑證提示後釋放（A/B） |
| Android | 有則用 Android Keystore／StrongBox（A/B/C），模擬器與無晶片裝置上 PIN 包裹（E） |
| Linux（Planned） | OS 金鑰庫（D）與 PIN 包裹底線（E）；晶片層級為 Planned |

**`CRY-13`** 在使用層級 A、B 或 C 的各平台，以登入用戶執行的程序無法在用戶批准釋放前從磁碟取得密保庫密鑰。

**`CRY-14`** 「hardware-sealed」聲明僅適用 Windows、macOS、iOS、Android。Linux 發佈後，密保庫密鑰由 OS 安全儲存保護，複製的應用程式資料夾對同一用戶在該處並非不可用。此限制凡聲稱出現處均重複。

完整層級行為、工作階段生命週期與 PIN 處理：[M2](milestones/m2-hardware-root-of-trust.md)。

---

## 4. 記憶體中的秘密處理

**`CRY-15`** 解密後的秘密存於恰有一個擁有者的可清除位元組緩衝區，不再顯示時清除。密保庫流程內永不轉為不可變字串類型，故不會留存至垃圾回收或進入崩潰傾印。

**`CRY-16`** 解密秘密材料不寫入日誌、崩潰回報、診斷檔或網絡本體。僅記錄生命週期與錯誤元資料。

**`CRY-18`** SSH 代理程式簽署僅在逐次請求批准後，為簽署操作釋放 SSH 私鑰。該密鑰僅用於簽署，並在操作後立即自工作記憶體清除；永不以明文離開密保庫。SSH 項目上的可選主機目標限制哪些主機可接收該密鑰。

**`CRY-19`** Apple 自動填寫擴充保留登入記錄本機副本之處，該副本在用途衍生密鑰下密封，僅持有提供與填寫登入所需的欄位，並在密保庫鎖定或自動填寫關閉時清除。

此領域殘餘缺口——輸入法文字、貼上路徑、剪貼簿管理器、無堆外隔離——列於 [open questions](open-questions.md#2-已知限制)，非腳註。

---

## 5. 備份與傳輸的信封加密

備份為版本化標頭加上整份文件的一份經驗證密文。

```
passphrase ──memory-hard KDF──► wrapping key ──► unwrap content key ──► decrypt document
```

- 內容密鑰隨機、用一次、使用後清除。
- 文件內每條秘密保有各自密文，在內容密鑰下重新密封，故離開裝置的文件中秘密永不以明文出現。
- 標頭僅含開啟本體所需：格式版本、KDF 參數、包裹的內容密鑰。標頭欄位經驗證；任一改動使本體無效。
- LAN 傳輸時密碼材料為配對令牌加每工作階段 PIN。令牌高熵且不傳輸；PIN 低熵且不參與工作階段密鑰，離線攻擊者無可測試之物。

**`CRY-17`** 被盜備份檔不產出密碼、類別名、項目標題或密保庫密鑰。

完整設計與拒絕方案：[M4](milestones/m4-zero-trust-transfer.md)。

---

## 6. 標準對照

供審閱者將我們詞彙對照公認來源。

| 領域 | 標準 | 與本設計的關係 |
|------|----------|-------------------------|
| 對稱加密 | FIPS 197, NIST SP 800-38D | 標準構造的 AES-256-GCM |
| 密鑰管理詞彙 | NIST SP 800-57 Part 1 | 「wrap」「derived key」「key lifetime」採標準意義 |
| 後量子 KEM | FIPS 203 (ML-KEM) | ML-KEM-768 |
| 密碼雜湊 / KDF | RFC 9106 (Argon2) | Argon2id，記憶體密集型 |
| 一次性密碼 | RFC 6238 (TOTP) | 匯入時保留每記錄參數 |
| 傳輸驗證 | RFC 8446 詞彙 | 非 TLS；密封模式遵循相同經驗證記錄模型 |
| WebAuthn 憑證 | WebAuthn Level 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Shipped，M7 |
| 漏洞處理 | ISO/IEC 29147, ISO/IEC 30111 | [SECURITY.md](SECURITY.md) 引用 |

點名標準描述我們實作的構造。**並不**表示產品在該標準下已驗證、認證或核准。見 [assurance](assurance.md)。

---

## 7. 不聲稱的事項

- **無 FIPS 140-3 驗證。** 未使用或聲稱已驗證模組。AES-256-GCM 與後量子 KEM 遵循具名標準；非認證。
- **無形式驗證。** 設計經審閱，未機器檢查或證明。
- **尚無第三方密碼審計。** 見 [assurance](assurance.md)。
- **不防禦已洩漏作業系統**，亦不防禦加密操作期間注入程序的程式碼。層級 E 上不防禦對 PIN 的離線攻擊。
- **密保庫內容無前向保密。** 密保庫密鑰設計為長期；每工作階段臨時性僅適用傳輸工作階段。
- **無可否認加密、無隱藏卷。** 僅一個密保庫，如其所示。
- **無驗證碼自動填寫。** 密碼自動填寫只填寫登入用戶名與密碼；一次性碼留在內建驗證器。
- **iOS 或 Android 上無 SSH 代理程式。** 那些平台儲存 SSH 金鑰項目但不執行代理程式；SSH 代理程式僅於 macOS 與 Windows 發佈。

---

## 8. Provenance

源自 2.0 至 2.4.1 Shipped 密碼行為，見
[M0](milestones/m0-foundation.md#33-密碼學與密鑰儲存)、
[M1](milestones/m1-secret-safe-vault.md#32-僅位元組秘密處理)、
[M2](milestones/m2-hardware-root-of-trust.md)、
[M3](milestones/m3-encrypted-data-store.md) 及
[M4](milestones/m4-zero-trust-transfer.md)，以及
[M7](milestones/m7-passkeys.md) 的通行密鑰簽名套件，以及已發佈的 2.3.4 與 2.3.8 功能（密碼自動填寫、密保庫項目類型與 SSH 代理程式簽署）。各平台 API 選擇、金鑰庫項目名、線路版面與精確成本參數依
[披露模型](documentation-set.md#披露模型) 保留。