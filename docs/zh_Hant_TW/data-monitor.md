# 本機資料監視器

一份實作手冊，讓您從應用程式外部，使用自行執行的封包擷取工具，
觀察 Zafonyx Local 透過網路傳送什麼。它是驗證步驟，而非
產品內部的描述。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 至 2.4.1（Shipped）；Planned 項目已標示 |
| **Platform** | macOS 與 Windows |
| **Read this with** | [資料保護](data-protection.md) 以了解聲稱的外泄路徑，[保證](assurance.md) 以了解什麼已驗證、什麼未驗證 |

---

## 1. 本手冊顯示什麼、不顯示什麼

產品的聲明範圍窄且可測試：沒有儲存密保庫資料的伺服器、沒有產品
分析，也沒有雲端同步。區域網路同步與單向分享僅為裝置對裝置。
當機回報為選用，可在設定中關閉。

本手冊讓您觀察歸因於應用程式程序的網路流量，並在 macOS 或 Windows 上
將其與該聲明比對。

它**會**顯示：

- 您執行動作時，應用程式程序連線的遠端位址。
- HTTPS 連線的伺服器名稱（SNI），若有。
- 每連線位元組計數器，讓您區分手握與傳輸。

它**不會**顯示：

- 載荷內容。不攔截 TLS，因此僅為中繼資料。
- 連線涉及哪個密保庫項目（若有）。
- 您未觸發的連線是否會在不同排程下發生。

---

## 2. 先決條件

| 需求 | macOS | Windows |
|-------------|-------|---------|
| 作業系統 | 任何目前的 macOS | 任何目前的 Windows |
| `rustnet` | 第三方開源終端機網路監視器。從其自身專案安裝：[安裝指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md)、[中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | 同一工具與安裝選項；擷取需要 Npcap（見下） |
| 封包擷取驅動程式 | 無——使用內建擷取介面 | **Npcap**，另行從其自身專案安裝。目前的發佈支援預設 Npcap 設定 |
| `jq` | Homebrew | Scoop、Chocolatey 或 winget |
| 提高權限的終端機 | `sudo` | 可能需要提高權限的終端機，視安裝 Npcap 時選擇的選項而定 |
| Zafonyx Local | 執行中，至少已解鎖，使程序存在 | 同上 |

`rustnet` 不屬於 Zafonyx Local，不隨其發佈，也不受其背書。其
輸出準確度僅取決於其自身的程序歸因。

---

## 3. 找出承載您流量的介面

裝置名稱不總是您預期的名稱，因此請檢查而非假設。

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

尋找 `Hardware Port: Wi-Fi` 區塊，並讀取其旁的 `Device:` 值——例如
`en1` 而非 `en0`。

與預設路由交叉檢查：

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

該輸出中的 `interface:` 值即要傳給擷取工具的值。

### 3.2 Windows

列出介面卡及其狀態：

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

`Name` 欄是介面卡的易記名稱，例如 `Wi-Fi`。擷取工具接受
該易記名稱或擷取驅動程式註冊該介面卡所用的裝置名稱，並
為您解析易記名稱。

若要查看工具自身認為可擷取的介面，以及它如何稱呼它們：

```powershell
rustnet --list-interfaces
```

將所選名稱傳給 `-i`，若含空白則加引號。

---

## 4. 僅擷取應用程式的連線

`--filter` 運算式僅保留歸因於應用程式程序的連線；其餘
選項使輸出機器可讀且可預期。

兩平台的旗標相同。僅 shell 續行語法與提高權限提示不同。

### 4.1 macOS

將 `en1` 替換為您的介面：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

將 `Wi-Fi` 替換為您的介面卡名稱；若安裝 Npcap 時限制擷取僅限管理員，
請以提高權限的終端機啟動：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShell 的續行字元是行尾的反引號，而非反斜線：

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 旗標的作用

- `--headless` — 無互動介面，適合管線處理。
- `--filter 'process:zafonyx'` — 限制為應用程式程序。比對是對程序名稱做
  不區分大小寫的子字串比對，因此同時符合 Windows 可執行檔名稱與
  macOS 程序名稱。
- `--output jsonl-delta` — 每事件一個 JSON 物件，輸出變更而非完整快照。
- `--refresh-interval 5000` — 五秒回報節奏。
- `--no-resolve-dns` — 位址保持數字形式，因此監視器本身不產生
  額外 DNS 流量。

---

## 5. 將串流縮減為要緊的記錄

下方的 `jq` 程式在兩平台完全相同；僅其前面的擷取命令
不同。macOS：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Windows 上，PowerShell 一行完成：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

僅當以下三個條件皆成立時才列印記錄：

1. `type` 為 `delta` 或 `snapshot`。
2. `connection_count` 大於零。
3. `connections` 陣列非空——第二道防線，使計數與陣列不一致時
   絕不產生空列。

每個輸出記錄中的欄位：

| 欄位 | 含義 |
|-------|---------|
| `type` | `snapshot` 或 `delta` |
| `ts` | 事件的時間戳 |
| `connection_count` | 此事件計數的連線數 |
| `pid`、`process` | 連線歸因的程序 |
| `remote` | 遠端位址與連接埠 |
| `sni` | HTTPS 的伺服器名稱，若有 |
| `proto` | 傳輸協定 |
| `bytes_sent`、`bytes_recv` | 此連線的位元組計數器 |

---

## 6. 保留工作階段記錄

將縮減後的記錄附加至暫存檔，以便之後檢閱該工作階段。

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

暫存檔未加密且不含密保庫內容，但會記錄您的裝置連線過的位址。
檢閱完成後請刪除。

---

## 7. 縮小至具伺服器名稱的 HTTPS 連線

若您只關心指名伺服器的連線，在 `select` 中加入一項：

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

預期這會隱藏不帶伺服器名稱的連線，包括純 DNS 及部分釘選或
IP 字面值連線。此篩選下結果為空並不證明沒有流量
發生——在得出該結論前請檢查未篩選的檔案。

---

## 8. 預期的伺服器名稱（允許清單）

`sni` 為下列名稱之一的記錄屬於預期流量。歸因於應用程式程序但指名
其他任何伺服器名稱的記錄屬於非預期，值得透過
[SECURITY.md](SECURITY.md) 中的管道回報。

清單取決於您安裝的版本。商店（帳號）版只連線 sentry.io 伺服器，而且只在「設定」中開著當機回報時才連線。單機版會連線下面全部四台。

### 8.1 商店（帳號）版

| 伺服器名稱（`sni`） | 用途 | 接收內容 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 當機回報，預設開啟，只在你保持開啟時才會傳送 | 技術性當機資訊；絕無密保庫資料 |

這是商店（帳號）版唯一連線的伺服器名稱。

### 8.2 單機版

| 伺服器名稱（`sni`） | 用途 | 接收內容 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 當機回報，預設開啟，只在你保持開啟時才會傳送 | 技術性當機資訊；絕無密保庫資料 |
| `app.passwordsafevault.com` | 更新檢查，看看有沒有新版本 | 無密保庫資料 |
| `api.circlecoin.me` | 訂單與付款，包含您的購買資訊 | 無密保庫資料 |
| `app.circlecoin.me` | 權益檢查，確認此裝置是否已付款 | 無密保庫資料 |

商店版只連線 sentry.io 伺服器，單機版會連線全部四台。它們都不會收到您的密保庫、項目標題或密保庫金鑰。如出現以應用程式之名的其他連線，請透過 [SECURITY.md](SECURITY.md) 中的管道告訴我們。

當機回報主機僅以名稱公布。應用程式針對該服務的設定不公布——[documentation-set.md](documentation-set.md) 中的披露模型保留設定細節與每台裝置的值。擷取結果無論如何都會顯示該主機。

### 8.3 本機網路傳輸（非公開伺服器）

區域網路同步與單向分享是同一區域網路（乙太網路或 Wi-Fi）上兩台裝置間的點對點。
它們不連線任何公開伺服器，因此此流量的擷取中不會出現伺服器
名稱——對等方是區域子網路上的位址，而非公開的 `sni`。

接收裝置僅在同步或分享配對視窗開啟時監聽，且僅於本機
網路介面。它不是開放伺服器：無法從網際網路連線，並在視窗結束時
停止監聽。

傳輸使用後量子工作階段握手與每則訊息本文的認證加密
（見[密碼學](cryptography.md)）。密保庫內容、項目中繼資料或密保庫金鑰
都不以明文傳送，且不傳送任何內容至網際網路。已退役的舊版協定
會被拒絕而非接受。

### 8.4 彙整應用程式實際連線的對象

收集工作階段中出現的不同伺服器名稱：

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Windows 上，針對 §6 中 PowerShell 命令寫出的暫存檔：

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

將結果與上方表格比對。含空行的項目為不帶伺服器名稱的連線——
純 DNS，或連線至位址而非名稱——無論如何都不構成關於應用程式的證據。

---

## 9. 可與聲明比對的工作階段

1. 在一個終端機啟動擷取，寫入暫存檔。
2. 鎖定應用程式並保持鎖定一分鐘。靜止時不應傳送任何內容。
3. 解鎖、揭示一個項目，並讓一組一次性驗證碼輪換。這些動作都應不連線
   任何對象；沒有伺服器可連線。
4. 觸發一個刻意使用網路的動作——更新檢查、權益檢查或已啟用的當機
   報告——並確認伺服器名稱是 §8 中預期名稱之一，且只有這類事件會
   產生記錄。
5. 停止擷取並讀取暫存檔。

---

## 10. 誠實解讀結果

- **未擷取到並非未傳送的證明。** 短暫工作階段只取樣一個視窗；您未觸發的
  排程在其之外。
- **平台要求時，連線至平台商店屬預期。** 權益會向發行它的商店檢查，
  如[資料保護](data-protection.md)所述。單機版另向其自有端點檢查
  權益與更新，列於 §8.2。
- **當機回報由使用者控制。** 若您啟用了它，當機可能產生乾淨工作階段不會有
  的連線。
- **監視器不是應用程式。** 歸因取決於擷取工具正確讀取程序
  表；標記為應用程式程序的位址是該工具的陳述。
- **程序歸因因平台而異。** 在 macOS 上，工具使用攜帶程序
  中繼資料的擷取介面。在 Windows 上，它偏好 Event Tracing for Windows，並在追蹤不可用時退回
  系統的連線表——在該退回情況下，極短命的程序可能在表快照之間被漏掉，
  且無通訊端所有者的列可能出現而沒有程序名稱。無程序名稱的記錄無論如何
  都不構成關於應用程式的證據。
- **這不是威脅模型的替代品。** 產品防禦與不防禦什麼見[威脅模型](threat-model.md)。
