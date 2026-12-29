# ローカルデータモニター

Zafonyx Local がネットワーク上に何を送るかを、アプリの外から、自分で動かすパケットキャプチャツールで
観察するための実践マニュアル。検証手順であり、製品内部の記述ではない。

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 から 2.4.1（Shipped）；Planned 項目は明記 |
| **Platform** | macOS と Windows |
| **Read this with** | 主張する流出経路は [データ保護](data-protection.md)、検証済み・未検証は [アシュアランス](assurance.md) |

---

## 1. 本マニュアルが示すもの・示さないもの

製品の主張は狭く検証可能: ボールトデータを保持するサーバーはなく、製品アナリティクスもクラウド同期もない。ローカルネットワーク同期と一方向共有はデバイス間のみ。クラッシュレポートは任意で、設定でオフにできる。

本マニュアルでは、アプリプロセスに帰属するネットワークトラフィックを観察し、見えたものをその主張と比較できる（macOS または Windows 上で）。

**示すもの:**

- ある操作を行っている間、アプリプロセスが接続するリモートアドレス。
- HTTPS 接続のサーバー名（SNI）。存在する場合。
- 接続ごとのバイトカウンタ。ハンドシェイクと転送を見分けられる。

**示さないもの:**

- ペイロード内容。TLS は傍受しないため、メタデータのみ。
- ある接続にどのボールトエントリ（あれば）が関与しているか。
- 自分がトリガーしなかった接続が別のスケジュールで発生したかどうか。

---

## 2. 前提条件

| 要件 | macOS | Windows |
|-------------|-------|---------|
| オペレーティングシステム | 現行の任意の macOS | 現行の任意の Windows |
| `rustnet` | 第三者製オープンソースのターミナルネットワークモニター。そのプロジェクトからインストール: [インストールガイド](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md)、[中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | 同じツールとインストーラー選択肢；キャプチャには Npcap が必要（下記参照） |
| パケットキャプチャドライバー | なし — 組み込みのキャプチャインターフェースを使用 | **Npcap**。そのプロジェクトから別途インストール。現行リリースはデフォルトの Npcap 設定に対応 |
| `jq` | Homebrew | Scoop、Chocolatey、または winget |
| 昇格ターミナル | `sudo` | Npcap インストール時の選択肢によっては昇格ターミナルが必要 |
| Zafonyx Local | 実行中、少なくともアンロック済みでプロセスが存在すること | 同じ |

`rustnet` は Zafonyx Local の一部でも、同梱でも、推奨でもない。その出力の正確さは、そのツール自身のプロセス帰属の正確さに依存する。

---

## 3. トラフィックを運ぶインターフェースを見つける

デバイス名は常に期待どおりとは限らないため、推測せず確認する。

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

`Hardware Port: Wi-Fi` のブロックを探し、その横の `Device:` の値を読む — 例えば `en0` ではなく `en1`。

デフォルトルートと照合する:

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

その出力の `interface:` の値がキャプチャツールに渡す値。

### 3.2 Windows

アダプターとその状態を列挙する:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

`Name` 列はアダプターのフレンドリ名、例えば `Wi-Fi`。キャプチャツールはそのフレンドリ名も、キャプチャドライバーがアダプターを登録するデバイス名も受け付け、フレンドリ名は自動で解決する。

ツール自身がキャプチャ可能とみなすインターフェースとその呼び名を見るには:

```powershell
rustnet --list-interfaces
```

選んだ名前を `-i` に渡す。スペースを含む場合は引用する。

---

## 4. アプリの接続のみをキャプチャする

`--filter` 式でアプリプロセスに帰属する接続だけを残す；残りのオプションは出力を機械可読かつ予測可能にする。

フラグは両プラットフォームで同じ。異なるのはシェルの行継続構文と昇格プロンプトのみ。

### 4.1 macOS

`en1` を自分のインターフェースに置き換える:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

`Wi-Fi` をアダプター名に置き換え、Npcap を管理者のみにキャプチャを制限する設定でインストールした場合はターミナルを昇格して起動する:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShell の行継続文字は行末のバッククォートであり、バックスラッシュではない:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 フラグの意味

- `--headless` — 対話型インターフェースなし、パイプ向け。
- `--filter 'process:zafonyx'` — アプリプロセスに限定。マッチングはプロセス名に対する大文字小文字非区別の部分一致のため、macOS のプロセス名だけでなく Windows の実行ファイル名にも一致する。
- `--output jsonl-delta` — イベントごとに 1 つの JSON オブジェクト。完全スナップショットではなく変更を出力する。
- `--refresh-interval 5000` — 5 秒の報告間隔。
- `--no-resolve-dns` — アドレスは数値のまま。モニター自身が追加の DNS トラフィックを発生させない。

---

## 5. ストリームを重要なレコードに絞る

下の `jq` プログラムは両プラットフォームで同一で、前に付くキャプチャコマンドだけが異なる。macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Windows では、PowerShell で同じことを 1 行に:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

すべての 3 条件が成立した場合のみレコードが出力される:

1. `type` が `delta` または `snapshot`。
2. `connection_count` が 0 より大きい。
3. `connections` 配列が空でない — 二重のガードとして、カウントと配列が食い違って空行が出力されることを防ぐ。

出力される各レコードのフィールド:

| フィールド | 意味 |
|-------|---------|
| `type` | `snapshot` または `delta` |
| `ts` | イベントのタイムスタンプ |
| `connection_count` | このイベントで数えた接続数 |
| `pid`, `process` | 接続が帰属するプロセス |
| `remote` | リモートアドレスとポート |
| `sni` | HTTPS のサーバー名（存在する場合） |
| `proto` | トランスポートプロトコル |
| `bytes_sent`, `bytes_recv` | この接続のバイトカウンタ |

---

## 6. セッションの記録を残す

絞ったレコードを作業ファイルに追記し、後からセッションを振り返れるようにする。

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

作業ファイルは暗号化されておらずボールト内容も保持しないが、デバイスが接続したアドレスは記録する。レビューが終わったら削除する。

---

## 7. サーバー名のある HTTPS 接続に絞る

サーバー名を名指す接続だけが興味の対象なら、`select` に条件を 1 つ足す:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

これによりサーバー名を持たない接続は隠れる。平文 DNS や、ピン留めされた接続、IP リテラル接続の一部を含む。このフィルタで空の結果が出ても、トラフィックが発生しなかった証拠にはならない — その結論に至る前にフィルタなしのファイルを確認する。

---

## 8. 想定されるサーバー名（許可リスト）

`sni` が下記の名前のいずれかであるレコードは想定内のトラフィック。アプリプロセスに帰属し、それ以外のサーバー名を持つレコードは想定外であり、[SECURITY.md](SECURITY.md) のチャネル経由で報告する価値がある。

リストはインストールしたバージョンによって変わります。ストア（アカウント）版が接続するのは sentry.io のサーバー 1 台だけで、設定でクラッシュレポートを有効にしている間のみです。単一マシン版は下の 4 台すべてに接続します。

### 8.1 ストア（アカウント）版

| サーバー名（`sni`） | 目的 | 受け取るもの |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | クラッシュレポート。既定で有効で、有効にしている間だけ送信されます | クラッシュの技術情報；ボールトの中身は含みません |

ストア（アカウント）版が接続するサーバー名はこれのみ。

### 8.2 単一マシン版

| サーバー名（`sni`） | 目的 | 受け取るもの |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | クラッシュレポート。既定で有効で、有効にしている間だけ送信されます | クラッシュの技術情報；ボールトの中身は含みません |
| `app.passwordsafevault.com` | 更新チェック。新しいバージョンがあるかを尋ねます | ボールトのデータなし |
| `api.circlecoin.me` | 注文と決済。購入情報を扱います | ボールトのデータなし |
| `app.circlecoin.me` | ライセンス確認。このデバイスが支払い済みかを確かめます | ボールトのデータなし |

ストア版が接続するのは sentry.io のサーバー 1 台のみ、単一マシン版は 4 台すべてです。いずれもボールト、エントリのタイトル、ボールト鍵を受け取ることはありません。アプリの名前で別の接続が見えたら、[SECURITY.md](SECURITY.md) のチャネル経由でお知らせください。

クラッシュレポートのホストは名前だけが公開されています。そのサービスのためのアプリの設定は公開されていません — [documentation-set.md](documentation-set.md) の開示モデルは設定詳細とデバイス固有の値を伏せます。キャプチャではいずれにせよホストが見えます。

### 8.3 ローカルネットワーク転送（公開サーバーではない）

ローカルネットワーク同期と一方向共有は同一ローカルネットワーク（Ethernet または Wi-Fi）上の 2 デバイス間のピアツーピア。パブリックサーバーには一切接続しないため、このトラフィックのキャプチャにはサーバー名が現れない — ピアはローカルサブネット上のアドレスであり、パブリックな `sni` ではない。

受信デバイスは同期または共有のペアリングウィンドウが開いている間のみ、ローカルネットワークインターフェース上でのみ待ち受ける。オープンサーバーではない: インターネットから到達できず、ウィンドウが閉じると待ち受けを止める。

転送はポスト量子セッションハンドシェイクと全メッセージ本文の認証付き暗号を使用する（[暗号設計](cryptography.md) を参照）。ボールト内容、エントリメタデータ、ボールト鍵が平文で流れることはなく、インターネットには何も送らない。廃止されたレガシープロトコルバージョンは受け入れず拒否する。

### 8.4 アプリが実際に接続した先を要約する

セッションで見られたサーバー名の重複を除去して収集する:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Windows では、§6 の PowerShell コマンドが書き出した作業ファイルに対して:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

結果を上の表と比較する。空行のあるエントリはサーバー名を持たない接続 — 平文 DNS や、名前ではなくアドレスに対して張られた接続 — であり、どちらの意味でもアプリに関する証拠にはならない。

---

## 9. 主張と比較できるセッション

1. 一方のターミナルでキャプチャを開始し、作業ファイルに書き出す。
2. アプリをロックし、1 分間ロックしたままにする。休止中は何も送られるべきではない。
3. アンロックし、エントリを 1 つ表示し、ワンタイムコードを 1 回ロールさせる。いずれも何にも接続すべきではない — 接続先のサーバーが存在しない。
4. 意図的にネットワークを使う操作 — 更新チェック、エンタイトルメントチェック、有効なクラッシュレポート — をトリガーし、サーバー名が §8 の想定名のいずれかであること、レコードを生むイベントがこの種のみであることを確認する。
5. キャプチャを停止し、作業ファイルを読む。

---

## 10. 結果を誠実に読む

- **何もキャプチャされなかったことは、何も送られなかった証拠ではない。** 短いセッションはある時間窓をサンプリングするだけであり、トリガーしなかったスケジュールはその外にある。
- **プラットフォームが要求する場合、プラットフォームストアへの接続は想定内。** エンタイトルメントは、それを発行したストアに対して確認される（[データ保護](data-protection.md) の記述どおり）。単一マシン版は加えて、§8.2 に列挙した独自のエンドポイントでエンタイトルメントと更新を確認する。
- **クラッシュレポートはユーザーが制御する。** 有効にしていれば、クリーンなセッションでは起きない接続がクラッシュで発生し得る。
- **モニターはアプリではない。** 帰属はキャプチャツールがプロセステーブルを正しく読むかに依存する；アプリプロセスにタグ付けされたアドレスは、そのツールの主張である。
- **プロセス帰属はプラットフォームで異なる。** macOS では、プロセスメタデータを運ぶキャプチャインターフェースを使う。Windows では Event Tracing for Windows を優先し、トレースが利用できない場合はシステムの接続テーブルにフォールバックする — そのフォールバックでは、非常に短命のプロセスがテーブルスナップショットの間で見逃され得るし、ソケット所有者のない行はプロセス名なしで現れ得る。プロセス名のないレコードは、どちらの意味でもアプリに関する証拠にはならない。
- **本書は脅威モデルの代替ではない。** 製品が何に対して守り、何に対して守らないかは [脅威モデル](threat-model.md) を参照。
