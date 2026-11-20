# Offene Fragen und bekannte Grenzen

Entscheidungen, die im veröffentlichten Design noch offen sind, sowie Grenzen des ausgelieferten Produkts, die Nutzer und Integratoren kennen sollten. Nichts hier verhindert das Lesen der Meilensteine.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.3.5 (ausgeliefert); offene Entscheidungen betreffen 2.4.0 bis 2.6.0 |
| **Verwenden mit** | [Zusicherung](assurance.md) und dem [Bedrohungsmodell](threat-model.md) |

---

## 1. Offene Umfangsentscheidungen

| # | Frage | Warum es wichtig ist | Aktuelle Tendenz |
|---|-------|----------------------|------------------|
| Q1 | Liegt ein Passkey in einem eigenen Store oder an einem Kontoeintrag? | Eine Schema-Entscheidung ist teuer rückgängig zu machen und beeinflusst Backup und Merge. | Separater Passkey-Store, Passkey-Liste in der Backup-Nutzlast, optionaler nicht-geheimer Link zu einem Kontoeintrag. Passkeys an Kontoeinträge hängen widerspricht der Invariante ein Datensatztyp pro Store. |
| Q2 | Welche Plattformen sind für die erste Passkey-Veröffentlichung im Umfang? | Die OS-Integrationsarbeit unterscheidet sich stark pro Plattform. | Windows und macOS zuerst; Mobilgeräte danach; Linux nur über eine optionale lokale Brücke und erst wenn die Plattform ausgeliefert ist. |
| Q3 | Ist ein hardware-gestütztes Schlüssel-Backend für Linux im Umfang? | Ohne eins gilt die Behauptung „Hardware-versiegelter Schlüssel“ nur für Windows, macOS, iOS, visionOS und Android. | Unentschieden. Bis dahin würde ein Linux-Build auf OS Secure Storage setzen und das angeben. |
| Q4 | Wie erholt sich ein Nutzer eine vergessene PIN auf einem Gerät ohne OS-Geste und ohne Hardware-versiegelte PIN-Kopie? | Diese Nutzer haben derzeit keinen Reset-Pfad. | Peer-unterstützte Wiederherstellung ist eine Option; die Alternative ist klar zu sagen, dass Wiederherstellung nicht verfügbar ist. |
| Q5 | Brauchen Kontodatensätze eine stabile Kennung? | Karten, Authenticator-Einträge, Krypto-Datensätze und Passkeys haben bereits eigene Kennungen. Konten werden noch über Kategorie und Titel adressiert. | Zurückgestellt, bis ein Feature Querverknüpfungen oder feinere Konfliktbehandlung braucht. |
| Q6 | Wird die lokale Brücke und Browser-Erweiterung für Passkeys jemals gebaut? | Ergänzt einen Loopback-Dienst und Wartung pro Browser. | Nur als Fallback, wenn der Plattform-Authenticator einen unterstützten Browser oder ein OS nicht abdeckt. |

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
| Die Geräte-Sperr-PIN ist kein Transfer-Credential | Teilen nutzt eine Session-PIN auf dem sendenden Gerät. Ein Empfänger braucht nie die Geräte-PIN des Senders. |

---

## 3. Kompatibilität und Upgrade-Regeln

- **Ältere Clients ignorieren neuere Datensatzlisten.** Ein Build, der einen Datensatztyp nicht kennt, merged, was er versteht, und lässt den Rest unberührt. Nutzer sollten jedes gekoppelte Gerät upgraden, bevor sie sich auf einen neuen Datensatztyp verlassen.
- **Legacy-Backup-Container werden abgelehnt, nicht gelesen.** Frühere Formate erfüllten die aktuelle Vertraulichkeitslatte nicht; ein Reader würde diese Schwäche erreichbar halten.
- **Protokollversionen sind abgeriegelt.** Ein Peer, der das aktuelle Transferprotokoll nicht anbietet, wird vor dem Verbinden abgelehnt. Es gibt keinen Downgrade-Pfad.
- **Ein korrupter oder nicht öffbarer Tresor erzeugt nie einen neuen Schlüssel.** Die App bleibt gesperrt und bietet einen expliziten, bestätigten Reset stattdessen.
- **Tresor-Chiffretext ist über Upgrades stabil.** Eine Schlüssel-Verwahrungsänderung schreibt den Wrap-Datensatz neu, nicht die Tresorinhalte.

---

## 4. Wie man hier eine Sicherheitsbehauptung liest

Behauptungen in diesen Dokumenten betreffen **ruhende Daten und Netzwerktransport**. Wenn ein Dokument sagt, der Schlüssel sei Hardware-versiegelt, meint es: Ein Angreifer, der Festplatte oder App-Daten-Ordner kopiert, kann nicht ohne Geste des Nutzers entpacken. Es bedeutet nicht, dass der laufende Prozess gegen Inspektion immun ist, und es deckt kein kompromittiertes Betriebssystem ab.

Wo oben eine Grenze auf eine Behauptung zutrifft, gewinnt die Grenze. Melden Sie Dokumentation, die diesem Abschnitt widerspricht, statt die stärkere Lesart anzunehmen.
