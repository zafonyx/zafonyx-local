# Lokaler Datenmonitor

Ein praktisches Handbuch, um zu beobachten, was Zafonyx Local über das Netzwerk sendet — von außerhalb der App,
mit einem Paketaufnahme-Werkzeug, das Sie selbst ausführen. Es ist ein Verifikationsrezept, keine Beschreibung der
Produktinterna.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); geplante Punkte gekennzeichnet |
| **Plattform** | macOS und Windows |
| **Zusammen lesen mit** | [Datenschutz](data-protection.md) für die beanspruchten Ausgabepfade, [Zusicherung](assurance.md) für das, was verifiziert ist und was nicht |

---

## 1. Was dieses Handbuch zeigt und was nicht

Die Behauptung des Produkts ist eng und testbar: Es gibt keinen Server, der Tresordaten speichert, keine
Produkt-Analytics und keinen Cloud-Sync. Lokaler Netzwerk-Sync und Einweg-Freigabe erfolgen nur Gerät-zu-Gerät.
Crash-Reporting ist optional und kann in den Einstellungen abgeschaltet werden.

Dieses Handbuch ermöglicht Ihnen, den Netzwerkverkehr zu beobachten, der dem App-Prozess zugeordnet wird, und das
Beobachtete mit dieser Behauptung zu vergleichen — unter macOS oder unter Windows.

Was es **zeigt**:

- Welche entfernten Adressen der App-Prozess kontaktiert, während Sie eine Aktion ausführen.
- Den Servernamen (SNI) einer HTTPS-Verbindung, wenn einer vorhanden ist.
- Byte-Zähler pro Verbindung, sodass Sie einen Handshake von einer Übertragung unterscheiden können.

Was es **nicht zeigt**:

- Payload-Inhalte. TLS wird nicht abgefangen, es handelt sich also nur um Metadaten.
- Welcher Tresoreintrag, falls überhaupt, an einer Verbindung beteiligt ist.
- Ob eine Verbindung, die Sie nicht ausgelöst haben, zu einem anderen Zeitplan stattgefunden hätte.

---

## 2. Voraussetzungen

| Anforderung | macOS | Windows |
|-------------|-------|---------|
| Betriebssystem | Jedes aktuelle macOS | Jedes aktuelle Windows |
| `rustnet` | Ein terminalbasierter Open-Source-Netzwerkmonitor eines Drittanbieters. Installieren Sie ihn aus seinem eigenen Projekt: [Installationsanleitung](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | Dasselbe Tool und dieselben Installationsoptionen; erfordert Npcap für die Aufnahme (siehe unten) |
| Paketaufnahme-Treiber | keiner — die integrierte Aufnahmeschnittstelle wird verwendet | **Npcap**, separat aus seinem eigenen Projekt installiert. Die Standard-Npcap-Einstellungen werden von aktuellen Releases unterstützt |
| `jq` | Homebrew | Scoop, Chocolatey oder winget |
| Erweitertes Terminal | `sudo` | Ein erweitertes Terminal kann erforderlich sein, je nach den Optionen, die bei der Npcap-Installation gewählt wurden |
| Zafonyx Local | Läuft, mindestens entsperrt, sodass der Prozess existiert | Dasselbe |

`rustnet` ist kein Teil von Zafonyx Local, wird nicht damit ausgeliefert und wird nicht von ihm empfohlen. Seine
Ausgabe ist nur so genau wie seine eigene Prozesszuordnung.

---

## 3. Finden Sie die Schnittstelle, die Ihren Verkehr trägt

Der Gerätename ist nicht immer der erwartete; prüfen Sie daher, statt anzunehmen.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Suchen Sie den Block `Hardware Port: Wi-Fi` und lesen Sie den Wert `Device:` daneben — zum Beispiel
`en1` statt `en0`.

Gegenprüfung mit der Standardroute:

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

Der Wert `interface:` in dieser Ausgabe ist derjenige, den Sie an das Aufnahme-Werkzeug übergeben.

### 3.2 Windows

Listen Sie die Adapter und ihren Status auf:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

Die Spalte `Name` ist der Anzeigename des Adapters, zum Beispiel `Wi-Fi`. Das Aufnahme-Werkzeug akzeptiert
entweder diesen Anzeigenamen oder den Gerätenamen, unter dem der Aufnahmetreiber den Adapter registriert, und
löst den Anzeigenamen für Sie auf.

Um die Schnittstellen zu sehen, die das Werkzeug selbst für aufnehmbar hält, und wie es sie nennt:

```powershell
rustnet --list-interfaces
```

Übergeben Sie den gewählten Namen an `-i`, in Anführungszeichen gesetzt, wenn er ein Leerzeichen enthält.

---

## 4. Nehmen Sie nur die Verbindungen der App auf

Der Ausdruck `--filter` behält nur Verbindungen, die dem App-Prozess zugeordnet sind; die übrigen Optionen
machen die Ausgabe maschinenlesbar und vorhersehbar.

Die Flags sind auf beiden Plattformen gleich. Nur die Shell-Zeilenfortsetzungssyntax und die erweiterte
Eingabeaufforderung unterscheiden sich.

### 4.1 macOS

Ersetzen Sie `en1` durch Ihre Schnittstelle:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Ersetzen Sie `Wi-Fi` durch Ihren Adapter Namen, und starten Sie das Terminal erweitert, wenn Npcap so installiert
wurde, dass die Aufnahme auf Administratoren beschränkt ist:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

PowerShells Zeilenfortsetzungszeichen ist ein Backtick am Zeilenende, kein Backslash:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 Was die Flags tun

- `--headless` — keine interaktive Oberfläche, geeignet für Pipes.
- `--filter 'process:zafonyx'` — auf den App-Prozess beschränken. Der Abgleich ist eine case-insensitive
  Teilzeichenkette gegen den Prozessnamen, sodass er sowohl den Windows-Executable-Namen als auch den
  macOS-Prozessnamen trifft.
- `--output jsonl-delta` — ein JSON-Objekt pro Ereignis; es werden Änderungen statt vollständiger Snapshots ausgegeben.
- `--refresh-interval 5000` — ein Meldeintervall von fünf Sekunden.
- `--no-resolve-dns` — Adressen bleiben numerisch, sodass der Monitor selbst keinen zusätzlichen DNS-Verkehr
  erzeugt.

---

## 5. Den Stream auf relevante Datensätze reduzieren

Das folgende `jq`-Programm ist auf beiden Plattformen identisch; nur der Aufnahmebefehl davor ändert sich.
Unter macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Unter Windows dasselbe als eine Zeile in PowerShell:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Ein Datensatz wird nur ausgegeben, wenn alle drei Bedingungen erfüllt sind:

1. `type` ist `delta` oder `snapshot`.
2. `connection_count` ist größer als null.
3. Das Array `connections` ist nicht leer — eine zweite Absicherung, damit ein Zähler und ein Array, die nicht
   übereinstimmen, nie eine leere Zeile erzeugen.

Felder in jedem ausgegebenen Datensatz:

| Feld | Bedeutung |
|------|---------|
| `type` | `snapshot` oder `delta` |
| `ts` | Zeitstempel des Ereignisses |
| `connection_count` | In diesem Ereignis gezählte Verbindungen |
| `pid`, `process` | Prozess, dem die Verbindung zugeordnet ist |
| `remote` | Entfernte Adresse und Port |
| `sni` | Servername für HTTPS, wenn vorhanden |
| `proto` | Transportprotokoll |
| `bytes_sent`, `bytes_recv` | Byte-Zähler für diese Verbindung |

---

## 6. Einen Datensatz der Session behalten

Hängen Sie die reduzierten Datensätze an eine temporäre Datei an, damit die Session danach überprüft werden kann.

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

Die temporäre Datei ist unverschlüsselt und enthält keine Tresorinhalte, aber sie verzeichnet die Adressen, die
Ihr Gerät kontaktiert hat. Löschen Sie sie, wenn die Überprüfung abgeschlossen ist.

---

## 7. Auf HTTPS-Verbindungen mit einem Servernamen eingrenzen

Wenn Sie nur Verbindungen interessieren, die einen Server benennen, fügen Sie einen Begriff zum `select` hinzu:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Erwarten Sie, dass dies Verbindungen ausblendet, die keinen Servernamen tragen, einschließlich einfachem DNS und
einiger gepinnter oder IP-Literal-Verbindungen. Ein leeres Ergebnis unter diesem Filter ist kein Beleg dafür, dass
kein Verkehr stattfand — prüfen Sie die ungefilterte Datei, bevor Sie diesen Schluss ziehen.

---

## 8. Die erwarteten Servernamen (Allow-List)

Ein Datensatz, dessen `sni` einer der untenstehenden Namen ist, ist erwarteter Verkehr. Ein Datensatz mit einem
anderen Servernamen, der dem App-Prozess zugeordnet ist, ist unerwartet und sollte über den Kanal in
[SECURITY.md](SECURITY.md) gemeldet werden.

Die Liste hängt davon ab, welche Version Sie installiert haben. Die Store-Version (Konto) kontaktiert nur den
sentry.io-Server, und nur solange Crash-Reporting in den Einstellungen aktiv ist. Die Single-Machine-Version
kontaktiert alle vier unten.

### 8.1 Store-Version (Konto)

| Servername (`sni`) | Zweck | Was er erhält |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Absturzberichte — standardmäßig aktiviert, nur gesendet, solange Sie sie eingeschaltet lassen | Technische Angaben zum Absturz; nie Ihr Tresor |

Das ist der einzige Servername, den die Store-Version (Konto) kontaktiert.

### 8.2 Single-Machine-Version

| Servername (`sni`) | Zweck | Was er erhält |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Absturzberichte — standardmäßig aktiviert, nur gesendet, solange Sie sie eingeschaltet lassen | Technische Angaben zum Absturz; nie Ihr Tresor |
| `app.passwordsafevault.com` | Update-Prüfung — fragt, ob es eine neuere Version gibt | Keine Tresordaten |
| `api.circlecoin.me` | Bestellungen und Zahlungen — Ihre Kaufdaten | Keine Tresordaten |
| `app.circlecoin.me` | Lizenzprüfung — bestätigt, dass dieses Gerät bezahlt hat | Keine Tresordaten |

Die Store-Version kontaktiert nur den sentry.io-Server, die Single-Machine-Version alle vier. Keiner davon erhält
Ihren Tresor, Ihre Eintragstitel oder Ihren Tresorschlüssel. Wenn etwas anderes unter dem Namen der App auftaucht,
sagen Sie uns Bescheid über den Kanal in [SECURITY.md](SECURITY.md).

Der Host für Absturzberichte wird nur namentlich veröffentlicht. Nichts über die Einrichtung der App für diesen
Dienst wird veröffentlicht — das Offenlegungsmodell in [documentation-set.md](documentation-set.md) hält
Konfigurationsdetails und gerätespezifische Werte zurück. Eine Aufnahme zeigt Ihnen den Host trotzdem.

### 8.3 Lokaler Netzwerktransfer (kein öffentlicher Server)

Lokaler Netzwerk-Sync und Einweg-Freigabe sind Peer-to-Peer zwischen zwei Geräten im selben lokalen Netzwerk
(Ethernet oder Wi-Fi). Sie kontaktieren keinen öffentlichen Server, daher erscheint in einer Aufnahme für diesen
Verkehr kein Servername — der Peer ist eine Adresse im lokalen Subnetz, kein öffentliches `sni`.

Das empfangende Gerät lauscht nur, während ein Sync- oder Freigabe-Pairing-Fenster offen ist, und nur auf der
lokalen Netzwerkschnittstelle. Es ist kein offener Server: Es ist nicht aus dem Internet erreichbar und stellt das
Lauschen ein, wenn das Fenster endet.

Der Transfer nutzt einen post-quanten Session-Handshake und authentifizierte Verschlüsselung jedes
Nachrichtentexts (siehe [Kryptographie](cryptography.md)). Keine Tresorinhalte, Eintragsmetadaten oder
Tresorschlüssel reisen im Klartext, und nichts wird ins Internet gesendet. Eine zurückgezogene ältere
Protokollversion wird abgelehnt statt akzeptiert.

### 8.4 Zusammenfassen, was die App tatsächlich kontaktiert hat

Erfassen Sie die unterschiedlichen Servernamen, die in einer Session gesehen wurden:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Unter Windows gegen die temporäre Datei, die der PowerShell-Befehl in §6 geschrieben hat:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Vergleichen Sie das Ergebnis mit den Tabellen oben. Einträge mit einer leeren Zeile sind Verbindungen, die keinen
Servernamen tragen — einfaches DNS oder eine Verbindung zu einer Adresse statt zu einem Namen — und sind in beide
Richtungen kein Beleg über die App.

---

## 9. Eine Session, die Sie mit der Behauptung vergleichen können

1. Starten Sie die Aufnahme in einem Terminal und schreiben Sie in die temporäre Datei.
2. Sperren Sie die App und lassen Sie sie eine Minute lang gesperrt. Während sie ruht, sollte nichts gesendet werden.
3. Entsperren, einen Eintrag aufdecken und einen Einmalcode rollieren lassen. Jede dieser Aktionen sollte
   nichts kontaktieren; es gibt keinen Server zu kontaktieren.
4. Lösen Sie eine absichtlich netzwerknutzende Aktion aus — eine Update-Prüfung, eine Berechtigungsprüfung oder
   einen aktivierten Crash-Report — und bestätigen Sie, dass der Servername einer der erwarteten Namen in §8 ist
   und dass nur diese Art von Ereignis einen Datensatz erzeugt.
5. Stoppen Sie die Aufnahme und lesen Sie die temporäre Datei.

---

## 10. Das Ergebnis ehrlich lesen

- **Nichts aufgenommen ist kein Beweis, dass nichts gesendet wurde.** Eine kurze Session tastet ein Fenster ab;
  ein Zeitplan, den Sie nicht ausgelöst haben, liegt außerhalb davon.
- **Eine Verbindung zu einem Plattform-Store ist erwartet, wo die Plattform eine verlangt.** Die Berechtigung
  wird gegen den Store geprüft, der sie ausgestellt hat, wie in
  [Datenschutz](data-protection.md) beschrieben. Die Single-Machine-Version prüft
  Berechtigung und Updates zusätzlich gegen ihre eigenen Endpunkte, aufgeführt in §8.2.
- **Crash-Reporting wird vom Nutzer kontrolliert.** Wenn Sie es aktiviert haben, kann ein Crash eine Verbindung
  erzeugen, die eine saubere Session nicht erzeugen würde.
- **Der Monitor ist nicht die App.** Die Zuordnung hängt davon ab, dass das Aufnahme-Werkzeug die Prozess-Tabelle
  korrekt liest; eine dem App-Prozess zugeordnete Adresse ist eine Aussage dieses Werkzeugs.
- **Die Prozesszuordnung unterscheidet sich je Plattform.** Unter macOS nutzt das Werkzeug die Aufnahmeschnittstelle,
  die Prozessmetadaten trägt. Unter Windows bevorzugt es Event Tracing for Windows und fällt auf die
  Verbindungstabellen des Systems zurück, wenn Tracing nicht verfügbar ist — in diesem Fall kann ein sehr
  kurzlebiger Prozess zwischen Tabellen-Snapshots verpasst werden, und Zeilen ohne Socket-Eigentümer können ohne
  Prozessnamen erscheinen. Ein Datensatz ohne Prozessnamen ist in beide Richtungen kein Beleg über die App.
- **Dies ist kein Ersatz für das Bedrohungsmodell.** Siehe [Bedrohungsmodell](threat-model.md) dafür, wogegen das
  Produkt sich verteidigt und wogegen nicht.
