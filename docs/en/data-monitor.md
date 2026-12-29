# Local data monitor

A hands-on manual for observing what Zafonyx Local sends over the network, from outside the app,
with a packet-capture tool you run yourself. It is a verification recipe, not a description of
the product's internals.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 through 2.4.1 (shipped); planned items marked |
| **Platform** | macOS and Windows |
| **Read this with** | [data protection](data-protection.md) for the claimed egress paths, [assurance](assurance.md) for what is and is not verified |

---

## 1. What this manual shows, and what it does not

The product's claim is narrow and testable: there is no server that stores vault data, no product
analytics, and no cloud sync. Local-network sync and one-way share are device-to-device only.
Crash reporting is optional and can be turned off in Settings.

This manual lets you watch the network traffic attributed to the app process and compare what you
see with that claim, on macOS or on Windows.

What it **does** show:

- Which remote addresses the app process contacts while you perform an action.
- The server name (SNI) of an HTTPS connection, when one is present.
- Per-connection byte counters, so you can tell a handshake from a transfer.

What it **does not** show:

- Payload contents. TLS is not intercepted, so this is metadata only.
- Which vault entry, if any, is involved in a connection.
- Whether a connection you did not trigger would have happened on a different schedule.

---

## 2. Prerequisites

| Requirement | macOS | Windows |
|-------------|-------|---------|
| Operating system | Any current macOS | Any current Windows |
| `rustnet` | A third-party, open-source terminal network monitor. Install it from its own project: [install guide](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | Same tool and installer options; requires Npcap for capture (see below) |
| Packet-capture driver | none — the built-in capture interface is used | **Npcap**, installed separately from its own project. Default Npcap settings are supported by current releases |
| `jq` | Homebrew | Scoop, Chocolatey, or winget |
| Elevated terminal | `sudo` | An elevated terminal may be required, depending on the options chosen when Npcap was installed |
| Zafonyx Local | Running, at least unlocked, so the process exists | Same |

`rustnet` is not part of Zafonyx Local, is not shipped with it, and is not endorsed by it. Its
output is only as accurate as its own process attribution.

---

## 3. Find the interface that carries your traffic

The device name is not always the one you expect, so check rather than assume.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Look for the `Hardware Port: Wi-Fi` block and read the `Device:` value beside it — for example
`en1` rather than `en0`.

Cross-check against the default route:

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

The `interface:` value in that output is the one to pass to the capture tool.

### 3.2 Windows

List the adapters and their status:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

The `Name` column is the adapter's friendly name, for example `Wi-Fi`. The capture tool accepts
either that friendly name or the device name the capture driver registers the adapter under, and
resolves the friendly name for you.

To see the interfaces the tool itself considers capturable, and what it calls them:

```powershell
rustnet --list-interfaces
```

Pass the chosen name to `-i`, quoted if it contains a space.

---

## 4. Capture only the app's connections

The `--filter` expression keeps only connections attributed to the app process; the remaining
options make the output machine-readable and predictable.

The flags are the same on both platforms. Only the shell continuation syntax and the elevated
prompt differ.

### 4.1 macOS

Replace `en1` with your interface:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Replace `Wi-Fi` with your adapter name, and start the terminal elevated if Npcap was installed
to restrict capture to administrators:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShell's line-continuation character is a backtick at the end of the line, not a backslash:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 What the flags do

- `--headless` — no interactive interface, suitable for piping.
- `--filter 'process:zafonyx'` — restrict to the app process. Matching is a case-insensitive
  substring against the process name, so it matches the Windows executable name as well as the
  macOS process name.
- `--output jsonl-delta` — one JSON object per event, emitting changes rather than full snapshots.
- `--refresh-interval 5000` — a five-second reporting cadence.
- `--no-resolve-dns` — addresses stay numeric, so no extra DNS traffic is generated by the
  monitor itself.

---

## 5. Reduce the stream to records that matter

The `jq` program below is identical on both platforms; only the capture command in front of it
changes. On macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

On Windows, the same thing as one line in PowerShell:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

A record is printed only when all three conditions hold:

1. `type` is `delta` or `snapshot`.
2. `connection_count` is greater than zero.
3. The `connections` array is non-empty — a second guard, so a count and an array that disagree
   never produce an empty row.

Fields in each emitted record:

| Field | Meaning |
|-------|---------|
| `type` | `snapshot` or `delta` |
| `ts` | Timestamp of the event |
| `connection_count` | Connections counted in this event |
| `pid`, `process` | Process the connection is attributed to |
| `remote` | Remote address and port |
| `sni` | Server name for HTTPS, when present |
| `proto` | Transport protocol |
| `bytes_sent`, `bytes_recv` | Byte counters for this connection |

---

## 6. Keep a record of the session

Append the reduced records to a scratch file so the session can be reviewed afterwards.

macOS:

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

Windows:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

The scratch file is unencrypted and holds no vault contents, but it does record the addresses
your device contacted. Delete it when the review is finished.

---

## 7. Narrowing to HTTPS connections with a server name

If you only care about connections that name a server, add one term to the `select`:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Expect this to hide connections that carry no server name, including plain DNS and some pinned or
IP-literal connections. An empty result under this filter is not evidence that no traffic
occurred — check the unfiltered file before drawing that conclusion.

---

## 8. The expected server names (allow-list)

A record whose `sni` is one of the names below is expected traffic. A record with any other
server name, attributed to the app process, is not expected and is worth reporting through the
channel in [SECURITY.md](SECURITY.md).

The list depends on which version you installed. The store (account) version contacts only the
sentry.io server, and only while crash reports are on in Settings. The single-machine version
contacts all four below.

### 8.1 Store (account) version

| Server name (`sni`) | Purpose | What it receives |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Crash reports, on by default, sent only while you leave them on | Technical details of the crash; never your vault |

That is the only server name the store (account) version contacts.

### 8.2 Single-machine version

| Server name (`sni`) | Purpose | What it receives |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Crash reports, on by default, sent only while you leave them on | Technical details of the crash; never your vault |
| `app.passwordsafevault.com` | Update check, to see whether a newer version is out | No vault data |
| `api.circlecoin.me` | Orders and payments, carrying your purchase details | No vault data |
| `app.circlecoin.me` | License check, confirming this device has paid | No vault data |

The store version contacts only the sentry.io server; the single-machine version contacts all
four. None of them ever receives your vault, your entry titles or your vault key. If something
else shows up under the app's name, tell us through the channel in
[SECURITY.md](SECURITY.md).

The crash-reporting host is published by name only. Nothing about the app's setup for that
service is published — the disclosure model in [documentation-set.md](documentation-set.md)
withholds configuration detail and per-device values. A capture shows you the host either way.

### 8.3 Local network transfer (not a public server)

Local network sync and one-way share are peer-to-peer between two devices on the same local
network (Ethernet or Wi-Fi). They do not contact any public server, so no server name appears in a
capture for this traffic — the peer is an address on the local subnet, not a public `sni`.

The receiving device listens only while a sync or share pairing window is open, and only on the
local network interface. It is not an open server: it is not reachable from the internet, and it
stops listening when the window ends.

The transfer uses a post-quantum session handshake and authenticated encryption of every message
body (see [cryptography](cryptography.md)). No vault contents, entry metadata, or vault key
travels in the clear, and nothing is sent to the internet. A retired legacy protocol version is
refused rather than accepted.

### 8.4 Summarise what the app actually contacted

Collect the distinct server names seen in a session:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

On Windows, against the scratch file written by the PowerShell command in §6:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Compare the result with the tables above. Entries with an empty line are connections that carry
no server name — plain DNS, or a connection made to an address rather than a name — and are not
evidence about the app either way.

---

## 9. A session you can compare with the claim

1. Start the capture in one terminal, writing to the scratch file.
2. Lock the app and leave it locked for a minute. Nothing should be sent while it rests.
3. Unlock, reveal one entry, and let one one-time code roll over. Each of these should contact
   nothing; there is no server to contact.
4. Trigger a deliberately network-using action — an update check, an entitlement check, or an
   enabled crash report — and confirm that the server name is one of the expected names in §8,
   and that this is the only kind of event that produces a record.
5. Stop the capture and read the scratch file.

---

## 10. Reading the result honestly

- **Nothing captured is not proof of nothing sent.** A short session samples a window; a
  schedule you did not trigger falls outside it.
- **A connection to a platform store is expected where the platform requires one.** Entitlement
  is checked against the store that issued it, as described in
  [data protection](data-protection.md). The single-machine version additionally checks
  entitlement and updates against its own endpoints, listed in §8.2.
- **Crash reporting is user-controlled.** If you enabled it, a crash may produce a connection
  that a clean session would not.
- **The monitor is not the app.** Attribution depends on the capture tool reading the process
  table correctly; an address tagged to the app process is a statement by that tool.
- **Process attribution differs by platform.** On macOS the tool uses the capture interface that
  carries process metadata. On Windows it prefers Event Tracing for Windows and falls back to the
  system's connection tables when tracing is unavailable — in that fallback, a very short-lived
  process can be missed between table snapshots, and rows with no socket owner can appear with
  no process name. A record with no process name is not evidence about the app either way.
- **This is not a substitute for the threat model.** See [threat model](threat-model.md) for what
  the product does and does not defend against.
