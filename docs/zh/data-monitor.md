# 本地数据监视器

一份动手操作手册：在应用外部使用您自行运行的数据包捕获工具，观察 Zafonyx Local 通过网络发送了什么。它是验证方法，而非产品内部实现的描述。

| | |
|---|---|
| **Document status** | Public |
| **适用版本** | 2.0 至 2.4.1（Shipped）；Planned 项已标注 |
| **平台** | macOS 与 Windows |
| **配合阅读** | [数据保护](data-protection.md) 了解所声明的外泄路径，[保障](assurance.md) 了解已验证与未验证内容 |

---

## 1. 本手册展示什么，不展示什么

产品的声明范围窄且可测试：没有存储密保库数据的服务器，没有产品分析，也没有云同步。本地网络同步与单向共享仅为设备到设备。崩溃报告可选，可在设置中关闭。

本手册让您观察归因于应用进程的网络流量，并在 macOS 或 Windows 上将其与上述声明对照。

它**确实**展示：

- 您执行操作时应用进程联系的远程地址。
- HTTPS 连接的服务器名称（SNI），若存在。
- 每连接字节计数，从而可区分握手与传输。

它**不**展示：

- 载荷内容。TLS 不被拦截，故仅为元数据。
- 连接涉及哪条密保库条目（若有）。
- 您未触发的连接是否会在不同时序发生。

---

## 2. 前提条件

| 要求 | macOS | Windows |
|-------------|-------|---------|
| 操作系统 | 任意当前 macOS | 任意当前 Windows |
| `rustnet` | 第三方开源终端网络监视器。从其自有项目安装：[安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md)、[中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | 同一工具与安装选项；捕获需要 Npcap（见下） |
| 数据包捕获驱动 | 无——使用内置捕获接口 | **Npcap**，从其自有项目单独安装。当前版本支持 Npcap 默认设置 |
| `jq` | Homebrew | Scoop、Chocolatey 或 winget |
| 提权终端 | `sudo` | 视安装 Npcap 时所选选项，可能需要提权终端 |
| Zafonyx Local | 运行中，至少已解锁，使进程存在 | 相同 |

`rustnet` 不属于 Zafonyx Local，不随其分发，也不获其背书。其输出准确度仅与自身的进程归因相当。

---

## 3. 找到承载流量的接口

设备名不一定如您预期，故请检查而非假定。

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

查找 `Hardware Port: Wi-Fi` 区块，读取其旁的 `Device:` 值——例如 `en1` 而非 `en0`。

与默认路由交叉核对：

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

该输出中的 `interface:` 值即传给捕获工具的值。

### 3.2 Windows

列出适配器及其状态：

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

`Name` 列为适配器的友好名称，例如 `Wi-Fi`。捕获工具接受该友好名称，或捕获驱动注册适配器时使用的设备名，并为您解析友好名称。

查看工具自身认为可捕获的接口及其名称：

```powershell
rustnet --list-interfaces
```

将所选名称传给 `-i`，若名称含空格则加引号。

---

## 4. 仅捕获应用的连接

`--filter` 表达式仅保留归因于应用进程的连接；其余选项使输出机器可读且可预测。

两个平台的标志相同。仅 shell 续行语法与提权提示不同。

### 4.1 macOS

将 `en1` 替换为您的接口：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

将 `Wi-Fi` 替换为您的适配器名称；若安装 Npcap 时限制仅管理员可捕获，请以提权终端启动：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShell 的续行符是行末的反引号，而非反斜杠：

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 各标志的作用

- `--headless`——无交互界面，适合管道输出。
- `--filter 'process:zafonyx'`——限制为应用进程。匹配为针对进程名的不区分大小写子串匹配，故同时匹配 Windows 可执行文件名与 macOS 进程名。
- `--output jsonl-delta`——每个事件一个 JSON 对象，输出变化而非完整快照。
- `--refresh-interval 5000`——五秒报告节奏。
- `--no-resolve-dns`——地址保持数字形式，故监视器本身不产生额外 DNS 流量。

---

## 5. 将数据流缩减为关键记录

下面的 `jq` 程序在两个平台上完全相同；仅其前面的捕获命令不同。macOS：

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Windows 上，在 PowerShell 中作为一行完成相同操作：

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

仅当三个条件同时成立时才打印记录：

1. `type` 为 `delta` 或 `snapshot`。
2. `connection_count` 大于零。
3. `connections` 数组非空——第二道防护，使计数与数组不一致时永不产生空行。

每条输出记录的字段：

| 字段 | 含义 |
|-------|---------|
| `type` | `snapshot` 或 `delta` |
| `ts` | 事件时间戳 |
| `connection_count` | 本事件计数的连接数 |
| `pid`, `process` | 连接所归因的进程 |
| `remote` | 远程地址与端口 |
| `sni` | HTTPS 的服务器名称，若存在 |
| `proto` | 传输协议 |
| `bytes_sent`, `bytes_recv` | 本连接的字节计数 |

---

## 6. 保留会话记录

将缩减后的记录追加到临时文件，以便事后审阅会话。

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

该临时文件未加密，不包含密保库内容，但确实记录您的设备联系过的地址。审阅完成后请删除。

---

## 7. 缩小到带服务器名称的 HTTPS 连接

若您只关心指明服务器的连接，在 `select` 中增加一项：

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

预期这会隐藏不带服务器名称的连接，包括纯 DNS 以及部分证书固定或直接使用 IP 的连接。对此过滤器得到空结果并不能证明没有流量发生——下结论前请检查未过滤的文件。

---

## 8. 预期服务器名称（允许列表）

若记录的 `sni` 为下列名称之一，则属于预期流量。归因于应用进程、但服务器名称为其他任何值的记录不属于预期，值得通过 [SECURITY.md](SECURITY.md) 中的渠道报告。

清单取决于你安装的版本。商店（账户）版只联系 sentry.io 服务器，而且只在「设置」里开着崩溃报告时才联系。单机版会联系下面全部四台。

### 8.1 商店（账户）版

| 服务器名称（`sni`） | 用途 | 接收内容 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 崩溃报告，默认开启，只在你保持开启时才会发送 | 技术性的崩溃信息；绝不涉及你的密保库 |

这是商店（账户）版联系的唯一服务器名称。

### 8.2 单机版

| 服务器名称（`sni`） | 用途 | 接收内容 |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | 崩溃报告，默认开启，只在你保持开启时才会发送 | 技术性的崩溃信息；绝不涉及你的密保库 |
| `app.passwordsafevault.com` | 更新检查，看看有没有新版本 | 不含密保库数据 |
| `api.circlecoin.me` | 订单与支付，包含你的购买信息 | 不含密保库数据 |
| `app.circlecoin.me` | 授权检查，确认这台设备是否已付费 | 不含密保库数据 |

商店版只联系 sentry.io 服务器，单机版会联系全部四台。它们都不会收到你的密保库、条目标题或密保库密钥。如果出现以应用之名的其他连接，请通过 [SECURITY.md](SECURITY.md) 中的渠道告诉我们。

崩溃报告的主机只公布名称。应用针对该服务的设置不做公布——[documentation-set.md](documentation-set.md) 中的披露模型保留配置细节与每设备值。无论如何，捕获都会向你显示该主机。

### 8.3 本地网络传输（非公开服务器）

本地网络同步与单向共享是同一本地网络（以太网或 Wi-Fi）上两台设备之间的点对点传输。它们不联系任何公开服务器，故此类流量的捕获中不会出现服务器名称——对等方是本地子网上的地址，而非公开的 `sni`。

接收设备仅在同步或共享配对窗口打开期间监听，且仅在本地网络接口上监听。它不是开放服务器：无法从互联网访问，且窗口结束时停止监听。

传输使用后量子会话握手以及对每条消息正文的认证加密（见[密码学](cryptography.md)）。密保库内容、条目元数据或密保库密钥均不以明文传输，也不向互联网发送任何内容。已退役的旧协议版本会被拒绝而非接受。

### 8.4 汇总应用实际联系的服务器

收集会话中出现的不同服务器名称：

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Windows 上，对 §6 中 PowerShell 命令写出的临时文件执行：

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

将结果与上表对照。空行条目是不带服务器名称的连接——纯 DNS，或直接连接地址而非名称——无论哪种，都不构成关于应用的证据。

---

## 9. 可与声明对照的会话

1. 在一个终端中启动捕获，写入临时文件。
2. 锁定应用并保持锁定一分钟。静置期间不应发送任何内容。
3. 解锁，揭示一条条目，并让一个一次性代码轮转。以上操作均不应联系任何对象；没有服务器可联系。
4. 触发一个刻意使用网络的行动——更新检查、权益检查或已启用的崩溃报告——并确认服务器名称为 §8 中的预期名称之一，且这是唯一会产生记录的此类事件。
5. 停止捕获并读取临时文件。

---

## 10. 如实解读结果

- **未捕获到内容不证明未发送内容。** 短暂会话仅采样一个窗口；您未触发的计划行为落在窗口之外。
- **平台要求处，联系平台商店属预期。** 权益针对签发它的商店检查，如[数据保护](data-protection.md)所述。单机版还会针对自身端点检查权益与更新，列于 §8.2。
- **崩溃报告由用户控制。** 若您启用了它，崩溃可能产生干净会话不会产生的连接。
- **监视器不是应用。** 归因取决于捕获工具是否正确读取进程表；标记为应用进程的地址是该工具的陈述。
- **进程归因因平台而异。** macOS 上工具使用携带进程元数据的捕获接口。Windows 上优先使用 Windows 事件跟踪，跟踪不可用时回退到系统连接表——在该回退路径中，极短暂进程可能在表快照之间被漏掉，且无套接字所有者的行可能显示为没有进程名。没有进程名的记录无论哪种都不构成关于应用的证据。
- **这不是威胁模型的替代品。** 见[威胁模型](threat-model.md) 了解产品防御什么、不防御什么。
