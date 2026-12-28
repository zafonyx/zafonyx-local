# Offene Fragen und bekannte Grenzen

Entscheidungen, die im veröffentlichten Design noch offen sind, sowie Grenzen des ausgelieferten Produkts, die Nutzer und Integratoren kennen sollten. Nichts hier verhindert das Lesen der Meilensteine.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); offene Entscheidungen betreffen 2.5.0 |
| **Verwenden mit** | [Zusicherung](assurance.md) und dem [Bedrohungsmodell](threat-model.md) |

---

## 1. Offene Umfangsentscheidungen

| # | Frage | Warum es wichtig ist | Aktuelle Tendenz |
|---|-------|----------------------|------------------|
| Q3 | Ist ein hardware-gestütztes Schlüssel-Backend für Linux im Umfang? | Ohne eins gilt die Behauptung „Hardware-versiegelter Schlüssel“ nur für Windows, macOS, iOS und Android. | Unentschieden. Bis dahin würde ein Linux-Build auf OS Secure Storage setzen und das angeben. |
| Q4 | Wie erholt sich ein Nutzer eine vergessene PIN auf einem Gerät ohne OS-Geste und ohne Hardware-versiegelte PIN-Kopie? | Diese Nutzer haben derzeit keinen Reset-Pfad. | Peer-unterstützte Wiederherstellung ist eine Option; die Alternative ist klar zu sagen, dass Wiederherstellung nicht verfügbar ist. |
| Q5 | Brauchen Kontodatensätze eine stabile Kennung? | Karten, Authenticator-Einträge, Krypto-Datensätze und Passkeys haben bereits eigene Kennungen. Konten werden noch über Kategorie und Titel adressiert. | Zurückgestellt, bis ein Feature Querverknüpfungen oder feinere Konfliktbehandlung braucht. |

Die früheren Passkey-Fragen wurden mit der 2.4.0-Veröffentlichung entschieden: Ein Passkey liegt in einem eigenen Store
mit einem optionalen nicht-geheimen Link zu einem Kontoeintrag; die Plattform-Authenticator-Integration deckt
Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ und Android 14+ ab; und ein lokaler WebAuthn-Daemon sowie eine
Browser-Erweiterung wurden nicht gebaut — der Credential-Provider des Betriebssystems ist der einzige Pfad.

---

## 2. Bekannte Grenzen

| Grenze | Was es in der Praxis bedeutet |
|--------|--------------------------------|
| Kein Hardware-versiegelter Schlüssel auf Linux (geplant) | Linux wird noch nicht unterstützt. Wenn es ausgeliefert wird, wird der Tresorschlüssel nur durch OS Secure Storage geschützt; ein kopierter App-Daten-Ordner ist dort für denselben Nutzer nicht unbrauchbar, anders als auf hardware-gestützten Plattformen. |
| Nur-PIN-Umschließung ist offline angreifbar | Nur auf Geräten ohne Sicherheitshardware. Eine kurze PIN ist bei Offline-Angriff schwach; der Einrichtungsbildschirm sagt das. |
| Ein live, bereits kompromittierter Prozess ist außerhalb des Umfangs | Hardware-Umschließung schützt Offline-Kopien und ruhenden Speicher. Sie besiegt keine Code-Injektion oder Hooking während einer kryptographischen Operation. |
| Backup-Passphrase-Entropie liegt beim Nutzer | Es wird nur eine Mindestlänge erzwungen. Eine schwache Passphrase schwächt den Container unabhängig vom KDF. |
| Keine Wiederherstellung bei verlorener Backup-Passphrase | By design. Kein Escrow, kein Server, kein Hintertür. |
| Ein Host im selben Netz kann ein Pairing-Fenster mit Scheinanfragen erschöpfen | Verfügbarkeits-Belästigung, solange ein Pairing-Code angezeigt wird; kein Effekt auf Vertraulichkeit. |
| Stilles Signieren ist by design unmöglich | Passkey-Assertions erfordern eine Nutzerpräsenz-Geste; ein Hintergrundprozess kann nicht im Namen des Nutzers asserten. |
| Passkey-Provider hat eine OS-Untergrenze | Für Plattform-Authenticator-Integration sind Windows 11 22H2, macOS 14, iOS/iPadOS 17 oder Android 14 nötig. Ältere Android- und Windows-10-Builds speichern und synchronisieren Passkeys weiterhin, ohne als Provider zu agieren; der geplante Linux-Build speichert und synchronisiert nur. |
| Passkey-Browser-Abdeckung unterscheidet sich | Unter macOS erstellen Safari neue Passkeys; Chrome kann bereits gespeicherte Passkeys nutzen; Edge und Firefox können keine neuen Passkeys erstellen. Unter Windows 11 22H2+ können Chrome und Edge Passkeys erstellen und nutzen; andere Browser sind nicht aufgeführt. Unter Android 14+ können Apps und Chrome Passkeys erstellen und nutzen; andere Browser sind nicht aufgeführt. |
| Password-Autofill-Abdeckung unterscheidet sich | Unter Apple ist Browser-Autofill nur in Safari verfügbar; andere Browser werden noch nicht unterstützt. Unter Android ist Chrome der getestete Browser und gebundene Apps können angeboten werden; andere Browser sind nicht aufgeführt. Unter Windows ist Web-Formular-Autofill nicht in diesem Build, weil die Browser-Erweiterung noch nicht ausgeliefert ist; nutzen Sie heute Auto-Type in der App. Verifikationscode-Autofill ist nicht enthalten. |
| SSH-Agent läuft nur auf dem Desktop | Der SSH-Agent wird unter macOS und Windows ausgeliefert. iOS und Android speichern SSH-Schlüsseleinträge, führen den Agenten aber nicht aus. |
| Verlust eines hardware-gebundenen Schlüssels kann ein Gerät stranden | Wenn Windows Hello entfernt, das TPM geleert oder das Profil verschoben wird, öffnet sich der Tresor auf diesem PC möglicherweise nicht mehr; aus einem exportierten Backup wiederherstellen oder von einem anderen Gerät synchronisieren. Es gibt keine Anbieter-Wiederherstellung. |
| Passkey-Attestation ist `none` | Die Registrierung beweist nicht, welcher Authenticator das Credential erstellt hat; eine Relying Party, die Attestation verlangt, wird nicht unterstützt. |
| Die Geräte-Sperr-PIN ist kein Transfer-Credential | Teilen nutzt eine Session-PIN auf dem sendenden Gerät. Ein Empfänger braucht nie die Geräte-PIN des Senders. |

---

## 3. Kompatibilität und Upgrade-Regeln

- **Ältere Clients ignorieren neuere Datensatzlisten.** Ein Build, der einen Datensatztyp nicht kennt, merged, was er versteht, und lässt den Rest unberührt. Nutzer sollten jedes gekoppelte Gerät upgraden, bevor sie sich auf einen neuen Datensatztyp verlassen.
- **Passkeys erreichen nur einen Peer ab 2.4.0.** Ein Sender lässt Passkeys für einen älteren Peer weg; dieser erhält weiterhin Passwörter und Authenticator-Einträge und synchronisiert sie weiter.
- **Tresoreintragstypen erreichen nur einen Peer ab 2.3.8.** Ein Build, der vor Eintragstypen liegt, bewahrt einen unbekannten Typ von einem neueren Peer auf und behandelt ihn nie als Login; aktualisieren Sie gekoppelte Geräte, bevor Sie sich auf SSH-Schlüssel-, API-Schlüssel- oder Schlüsselpaar-Einträge verlassen.
- **Legacy-Backup-Container werden abgelehnt, nicht gelesen.** Frühere Formate erfüllten die aktuelle Vertraulichkeitslatte nicht; ein Reader würde diese Schwäche erreichbar halten.
- **Protokollversionen sind abgeriegelt.** Ein Peer, der das aktuelle Transferprotokoll nicht anbietet, wird vor dem Verbinden abgelehnt. Es gibt keinen Downgrade-Pfad.
- **Ein korrupter oder nicht öffbarer Tresor erzeugt nie einen neuen Schlüssel.** Die App bleibt gesperrt und bietet einen expliziten, bestätigten Reset stattdessen.
- **Tresor-Chiffretext ist über Upgrades stabil.** Eine Schlüssel-Verwahrungsänderung schreibt den Wrap-Datensatz neu, nicht die Tresorinhalte.

---

## 4. Wie man hier eine Sicherheitsbehauptung liest

Behauptungen in diesen Dokumenten betreffen **ruhende Daten und Netzwerktransport**. Wenn ein Dokument sagt, der Schlüssel sei Hardware-versiegelt, meint es: Ein Angreifer, der Festplatte oder App-Daten-Ordner kopiert, kann nicht ohne Geste des Nutzers entpacken. Es bedeutet nicht, dass der laufende Prozess gegen Inspektion immun ist, und es deckt kein kompromittiertes Betriebssystem ab.

Wo oben eine Grenze auf eine Behauptung zutrifft, gewinnt die Grenze. Melden Sie Dokumentation, die diesem Abschnitt widerspricht, statt die stärkere Lesart anzunehmen.
