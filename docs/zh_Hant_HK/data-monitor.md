# 本機資料監控

用於從應用程式外部觀察 Zafonyx Local 透過網絡傳送什麼的手動指南——使用你自己執行的封包擷取工具。它是驗證配方，不是產品內部的描述。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 至 2.4.1（Shipped）；Planned 項目已標註 |
| **Platform** | macOS 與 Windows |
| **Read this with** | [data protection](data-protection.md) 了解所聲稱的外流路徑，[assurance](assurance.md) 了解什麼已驗證、什麼未驗證 |

---

## 1. 本手冊展示什麼，以及不展示什麼

產品的聲稱範圍窄且可測試：沒有伺服器儲存密保庫資料、沒有產品分析、沒有雲端同步。本機網絡同步與單向共用僅為裝置對裝置。崩潰回報是選項，可在設定中關閉。

本手冊讓你觀察歸因於應用程式程序的網絡流量，並在 macOS 或 Windows 上將所見與該聲稱比對。

它**會**展示：

- 你在執行動作時，應用程式程序聯絡哪些遠端位址。
- HTTPS 連線的伺服器名稱（SNI），若有。
- 每連線的位元組計數，讓你分辨交握與傳輸。

它**不會**展示：

- 承載內容。TLS 不被攔截，故僅為元資料。
- 連線涉及哪個密保庫項目（若有）。
- 你未觸發的連線是否原本會在不同時間表發生。

---

## 2. 先決條件

| 需求 | macOS | Windows |
|-------------|-------|---------|
| 作業系統 | 現行 macOS | 現行 Windows |
| `rustnet` | 第三方開源終端網絡監控工具。自其專案安裝：[install guide](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md)、[中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | 同一工具與安裝選項；擷取須 Npcap（見下） |
| 封包擷取驅動程式 | 無——使用內建擷取介面 | **Npcap**，自其專案另行安裝。現行版本支援預設 Npcap 設定 |
| `jq` | Homebrew | Scoop、Chocolatey 或 winget |
| 提升權限終端 | `sudo` | 視安裝 Npcap 時所選選項而定，可能需要提升權限終端 |
| Zafonyx Local | 執行中，至少已解鎖，使程序存在 | 相同 |

`rustnet` 不屬於 Zafonyx Local、不隨其發佈，亦未獲其背書。其輸出僅與其自身程序歸因一樣準確。

---

## 3. 找出承載你流量的介面

裝置名稱不一定是你預期的那個，故應查核而非假設。

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

尋找 `Hardware Port: Wi-Fi` 區塊並讀取其旁的 `Device:` 值——例如 `en1` 而非 `en0`。

對照預設路由：

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

該輸出中的 `interface:` 值即傳給擷取工具的那個。

### 3.2 Windows

列出介面卡及其狀態：

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

`Name` 欄是介面卡的易記名稱，例如 `Wi-Fi`。擷取工具接受該易記名稱或擷取驅動程式登錄介面卡所用的裝置名稱，並為你解析易記名稱。

查看工具本身認為可擷取的介面及其稱呼：

```powershell
rustnet --list-interfaces
```

將所選名稱傳給 `-i`，若含空格則加引號。

---

## 4. 只擷取應用程式的連線

`--filter` 表達式只保留歸因於應用程式程序的連線；其餘選項使輸出可機器讀取且可預測。

兩平台的旗標相同。僅 shell 續行語法與提升權限提示不同。

### 4.1 macOS

將 `en1` 換成你的介面：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

將 `Wi-Fi` 換成你的介面卡名稱；若安裝 Npcap 時選擇限制擷取予管理員，請以提升權限終端啟動：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShell 的續行字元是行尾的重音符（backtick），不是反斜線：

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 各旗標的作用

- `--headless`——無互動介面，適合管道。
- `--filter 'process:zafonyx'`——限制於應用程式程序。比對為對程序名稱的大小寫不敏感子字串，故同時符合 Windows 執行檔名稱與 macOS 程序名稱。
- `--output jsonl-delta`——每個事件一個 JSON 物件，發出變更而非完整快照。
- `--refresh-interval 5000`——五秒報告節奏。
- `--no-resolve-dns`——位址保持數字形式，故監控工具本身不產生額外 DNS 流量。

---

## 5. 將資料流縮減為重要記錄

以下 `jq` 程式兩平台相同；僅其前面的擷取指令不同。在 macOS：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

在 Windows，同樣內容作為 PowerShell 的一行：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

僅當三項條件同時成立時才印出記錄：

1. `type` 為 `delta` 或 `snapshot`。
2. `connection_count` 大於零。
3. `connections` 陣列非空——第二道防衛，使計數與陣列不一致時永不產生空列。

每條發出記錄的欄位：

| 欄位 | 意義 |
|-------|---------|
| `type` | `snapshot` 或 `delta` |
| `ts` | 事件時間戳 |
| `connection_count` | 此事件計數的連線數 |
| `pid`, `process` | 連線歸因的程序 |
| `remote` | 遠端位址與連接埠 |
| `sni` | HTTPS 的伺服器名稱，若有 |
| `proto` | 傳輸協議 |
| `bytes_sent`, `bytes_recv` | 此連線的位元組計數 |

---

## 6. 保留工作階段記錄

將縮減後的記錄附加至暫存檔，以便事後審閱工作階段。

macOS：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

暫存檔未加密且不含密保庫內容，但確實記錄你的裝置聯絡過的位址。審閱完成後請刪除。

---

## 7. 縮小至具伺服器名稱的 HTTPS 連線

若你只關心具名伺服器的連線，在 `select` 中加一項：

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

預期這會隱藏不帶伺服器名稱的連線，包括純 DNS 及部分固定或 IP 字面連線。此篩選下結果為空並非沒有流量的證據——得出該結論前請先檢查未篩選的檔案。

---

## 8. 預期的伺服器名稱（允許清單）

記錄的 `sni` 為下列名稱之一即屬預期流量。歸因於應用程式程序而具其他任何伺服器名稱的記錄屬預期之外，值得透過 [SECURITY.md](SECURITY.md) 中的渠道回報。

清單取決於你安裝的版本。商店（帳號）版只連線 sentry.io 伺服器，而且只在「設定」中開著崩潰回報時才連線。單機版會連線下面全部四台。

### 8.1 商店（帳號）版

| 伺服器名稱（`sni`） | 用途 | 接收什麼 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 崩潰回報，預設開啟，只在你保持開啟時才會傳送 | 技術性的崩潰資訊；永不涉及你的密保庫 |

這是商店（帳號）版唯一聯絡的伺服器名稱。

### 8.2 單機版

| 伺服器名稱（`sni`） | 用途 | 接收什麼 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 崩潰回報，預設開啟，只在你保持開啟時才會傳送 | 技術性的崩潰資訊；永不涉及你的密保庫 |
| `app.passwordsafevault.com` | 更新查核，看看有沒有新版本 | 無密保庫資料 |
| `api.circlecoin.me` | 訂單與付款，包含你的購買資訊 | 無密保庫資料 |
| `app.circlecoin.me` | 權利查核，確認此裝置是否已付費 | 無密保庫資料 |

商店版只聯絡 sentry.io 伺服器，單機版會聯絡全部四台。它們都不會收到你的密保庫、項目標題或密保庫密鑰。如出現以應用程式之名的其他連線，請透過 [SECURITY.md](SECURITY.md) 中的渠道告訴我們。

崩潰回報主機僅以名稱公佈。應用程式針對該服務的設定不作公佈——[documentation-set.md](documentation-set.md) 中的披露模型保留設定細節與每裝置數值。無論如何，擷取都會顯示該主機。

### 8.3 本機網絡傳輸（非公開伺服器）

本機網絡同步與單向共用為同一本機網絡（乙太網絡或 Wi-Fi）上兩部裝置之間的對等傳輸。它們不聯絡任何公開伺服器，故此流量的擷取中不會出現伺服器名稱——對等方是本機子網上的位址，不是公開 `sni`。

接收裝置僅在同步或共用配對視窗開啟期間監聽，且僅在本機網絡介面上。它不是開放伺服器：無法自互聯網到達，並在視窗結束時停止監聽。

傳輸使用後量子工作階段交握及每條訊息本體的經驗證加密（見 [cryptography](cryptography.md)）。密保庫內容、項目元資料或密保庫密鑰均不以明文傳送，亦不向互聯網傳送任何內容。已退役的舊協議版本被拒絕而非接受。

### 8.4 摘要應用程式實際聯絡了什麼

收集工作階段中所見的不同伺服器名稱：

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

在 Windows，針對 §6 的 PowerShell 指令寫出的暫存檔：

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

將結果與上表比對。空行項目是不帶伺服器名稱的連線——純 DNS，或向位址而非名稱建立的連線——無論如何都不是關於應用程式的證據。

---

## 9. 可與聲稱比對的工作階段

1. 在一個終端啟動擷取，寫入暫存檔。
2. 鎖定應用程式並保持鎖定一分鐘。靜置期間不應傳送任何內容。
3. 解鎖、揭示一個項目，並讓一個一次性碼輪換。每項都應不聯絡任何內容；沒有可聯絡的伺服器。
4. 觸發一個刻意使用網絡的動作——更新查核、權利查核，或已啟用的崩潰回報——確認伺服器名稱是 §8 的預期名稱之一，且這是唯一會產生記錄的事件類型。
5. 停止擷取並讀取暫存檔。

---

## 10. 誠實閱讀結果

- **沒有擷取到並非沒有傳送的證據。** 短工作階段只取樣一個視窗；你未觸發的時間表落在其外。
- **在平台要求之處，連線至平台商店屬預期。** 權利對照核發它的商店查核，如 [data protection](data-protection.md) 所述。單機版額外對照自身端點查核權利與更新，列於 §8.2。
- **崩潰回報由用戶控制。** 若你啟用了它，崩潰可能產生乾淨工作階段不會有的連線。
- **監控工具不是應用程式。** 歸因取決於擷取工具正確讀取程序表；標記予應用程式程序的位址是該工具的陳述。
- **程序歸因因平台而異。** 在 macOS，工具使用承載程序元資料的擷取介面。在 Windows，它優先使用 Windows 事件追蹤（Event Tracing for Windows），追蹤不可用時回退至系統連線表——在該回退中，極短命程序可能在表快照之間被漏掉，而無通訊端擁有者的列可能出現而無程序名稱。無程序名稱的記錄無論如何都不是關於應用程式的證據。
- **這不取代威脅模型。** 產品防禦與不防禦什麼見 [threat model](threat-model.md)。
