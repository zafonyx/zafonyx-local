# M6 — Wallet: Kryptowährung

| | |
|---|---|
| **Version** | 2.5.0 |
| **Status** | Planned — Datensatzform im Wallet-Design festgelegt, damit sie nicht neu aufgerollt wird |
| **Hängt ab von** | M5 (Wallet-Seite, Store-Muster pro Datensatz) |
| **Schaltet frei** | — |
| **Thema** | Krypto-Backups speichern, ohne eine Krypto-Wallet zu werden |

---

## 1. Ziel

Einem Nutzer ermöglichen, das Wiederherstellungsmaterial einer Krypto-Wallet im selben lokalen Tresor zu halten, als eigenen Datensatztyp:

- Netzwerk-bewusste Datensätze (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, andere).
- Öffentliche Felder (E-Mail, Adresse, Memo, Ableitungspfad) ohne Aufdeck-Schritt lesbar.
- Geheime Felder (Recovery-Wörter, zusätzliche Passphrase, privater Schlüssel, erweiterter öffentlicher Schlüssel) mit dem Tresorschlüssel verschlüsselt.
- Keine Chain-Interaktion: kein Saldo, Senden, Empfangen, keine Netzwerkaufrufe, keine Schlüsselerzeugung und keine Adress-Ableitung.

Der Zweck ist sichere Speicherung und lesbare Wiederherstellung, kein Ersatz für eine Wallet-App.

---

## 2. Problem

Krypto-Wiederherstellungsmaterial passt weder zu einem Konto noch zu einer Bankkarte:

- Eine Recovery-Phrase oder ein privater Schlüssel ist kein Passwort, und der Datensatz hat weder Benutzername noch URL.
- Wallets umspannen mehrere Netzwerke mit unterschiedlichen Backup-Formen.
- Öffentliche Informationen müssen lesbar sein, während Wiederherstellungsmaterial standardmäßig nie angezeigt werden darf.
- Diese Felder auf den Konten-Store zu legen würde jeden Kontopfad netzwerk-bewusst machen und riskieren, eine Seed-Phrase über Kontosuche oder Backup preiszugeben.

M5 verwarf eine geteilte Wallet-Liste mit Typfeld aus demselben Grund wie bei Karten: Zwei Schemata in einer Liste scheitern gemeinsam und zwingen jedes Release, Zeilen zu tolerieren, die es nicht bearbeiten kann.

---

## 3. Design

### 3.1 Datensatztyp

| Element | Wert |
|------|-------|
| Speicher | Eigene flache Datensatzliste, gleicher Stil wie Authenticator-Einträge und Karten |
| Backup-Schlüssel | Eigene optionale Liste in der Backup-Nutzlast |
| Merge | Neu-Verschlüsseln über die ID, nach Karten |
| Kompatibilität | Ein Build vor 2.5.0 ignoriert die Krypto-Liste; ein 2.5.0-Build führt sie zusammen; eine leere Liste wird weggelassen |

### 3.2 Felder

Ein Krypto-Datensatz enthält eine eigene ID, das Netzwerk, einen optionalen Asset-Namen, ein Anzeige-Label, eine optionale E-Mail, die öffentliche Adresse, ein optionales Memo oder Ziel-Tag, einen optionalen Ableitungspfad und einen Zeitpunkt der letzten Aktualisierung — plus bis zu vier geheime Felder.

**Recovery-Wörter, zusätzliche Passphrase, privater Schlüssel und erweiterter öffentlicher Schlüssel sind Chiffretext.** Jedes andere Feld ist vertrauliche Metadaten. Mindestens eines aus Recovery-Wörter, privater Schlüssel oder erweiterter öffentlicher Schlüssel ist erforderlich.

E-Mail, Adresse, Memo und Ableitungspfad werden ohne Aufdeck-Schritt angezeigt. Recovery-Wörter, zusätzliche Passphrase, privater Schlüssel und erweiterter öffentlicher Schlüssel bleiben maskiert, bis sie aufgedeckt werden.

### 3.3 Netzwerke

| Netzwerk | Typisches Backup-Material |
|---------|-------------------------|
| Bitcoin | Adresse, Wortliste, optionale Passphrase, privater Schlüssel, erweiterter öffentlicher Schlüssel, Ableitungspfad |
| Ethereum | Adresse, Wortliste, optionale Passphrase, privater Schlüssel oder Keystore-Export; optionaler Asset-Name |
| BNB chain | Adresse, Wortliste, privater Schlüssel, optionales Memo; optionaler Asset-Name |
| Tron | Adresse, Wortliste oder privater Schlüssel; optionaler Asset-Name |
| Solana | base58-Adresse, Wortliste oder privater Schlüssel |
| XRP | Adresse plus Ziel-Tag |
| Litecoin | Backup in Bitcoin-Form |
| Dogecoin | Adresse, Wortliste oder privater Schlüssel |
| Andere | Vom Nutzer vergebener Name, mit den Feldern, die der Nutzer angibt |

Gemeinsame Felder für jedes Netzwerk: Netzwerk, Label, E-Mail, Adresse, Recovery-Wörter, privater Schlüssel.

Hat ein wiederhergestellter Datensatz ein Feld, das der Editor normalerweise verbirgt, wird das Feld trotzdem angezeigt, damit der Wert nicht eingesperrt ist.

Die Adressform ist eine **nicht blockierende Warnung**; Speichern wird nie verweigert. Jedes unterstützte Netzwerk hat einen leichten Form-Hinweis (Präfix oder Längenfamilie), und „andere“ hat keine Prüfung.

Der BNB-Eintrag bedeutet eine BNB-chain-Wallet, kein Exchange-Login, kein API-Key und kein API-Secret. Exchange-Zugangsdaten bleiben Konten.

### 3.4 Verschlüsselung

- Tresorschlüssel und denselben Authenticated-Encryption-Dienst wie für Passwörter, Authenticator-Secrets und Karten für die vier geheimen Felder wiederverwenden.
- Nur zum Aufdecken, Bearbeiten, Kopieren oder Neu-Verschlüsseln bei der Wiederherstellung entschlüsseln.
- Entschlüsselte Bytes nach der Nutzung löschen.
- Nie Recovery-Wörter, die zusätzliche Passphrase, einen privaten Schlüssel oder einen erweiterten öffentlichen Schlüssel protokollieren.
- Bei der Wiederherstellung jedes vorhandene Secret mit dem lokalen Schlüssel neu verschlüsseln. Ein fehlgeschlagenes Secret lässt die Liste scheitern; nie eine partielle Krypto-Liste schreiben.
- Beim Laden ein fehlgeschlagenes Secret nicht durch einen leeren Wert ersetzen; es als unlesbar anzeigen.
- Leere optionale Secrets werden weggelassen, nicht als leere Chiffretexte gespeichert.

### 3.5 Wallet-UI

Die Wallet-Seite erhält ein Steuerelement **Bankkarten | Krypto**. Das Umschalten verändert den jeweils anderen Store nicht.

- Das Hinzufügen eines Krypto-Datensatzes beginnt mit einer Netzwerk-Auswahl; der Editor zeigt danach die Felder für dieses Netzwerk.
- Listenzeile: Netzwerkname, Label, E-Mail, gekürzte Adresse und Memo, wenn gesetzt.
- Die Suche filtert nur Netzwerk, Asset-Name, Label, E-Mail, Adresse und Memo; sie entschlüsselt kein Secret.
- Adresse und Memo aus der Zeile kopieren; die geheimen Felder nur aus dem aufgedeckten Editor über den Clipboard-Service kopieren.
- Vorschlags-Label wenn leer: Netzwerkname plus gekürzte Adresse.
- Das Löschen eines Krypto-Datensatzes entfernt nur diesen; es berührt weder Karten, Konten noch Authenticator-Datensätze.

### 3.6 Merge-Verhalten

- Gleiche ID: die neuere Aktualisierungszeit gewinnt.
- Unbekannte ID: anhängen.
- Nie über Label oder Adresse abgleichen.
- Unbekannte Felder eines Datensatzes erhalten, damit ein neueres Feld nicht durch ein älteres Speichern entfernt wird.
- Wiederherstellungs-Reihenfolge: Konten, Authenticator-Einträge, Karten, Krypto-Datensätze.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| Separater Krypto-Store | Ein Schema, eine Fehlerdomäne, unabhängiger Merge und Backup-Schlüssel |
| Getrennt vom Karten-Store | Unterschiedliche Sensitivität und unterschiedlicher Bearbeitungsfluss |
| Netzwerk ist ein gespeicherter Wert, kein Freitext-Label | Bitcoin, Ethereum und BNB müssen echte Typen sein, die die UI korrekt darstellt |
| Öffentliche Felder im Klartext, Secrets verschlüsselt | Adresse und Memo müssen lesbar sein; Wiederherstellungsmaterial darf es nicht |
| Nur Speicherung | Chain-Funktionen würden Netzwerkaufrufe, Adress-Ableitung und eine deutlich größere Angriffsfläche hinzufügen |
| Ableitungspfad und erweiterter öffentlicher Schlüssel als Text gespeichert | Der Nutzer fügt ein Backup ein; die App berechnet oder validiert keine Wallet |
| Adress-Abweichung ist eine Warnung | Eine gültige, aber ungewöhnliche Adresse darf nicht blockiert werden |

Verworfen: Konto-Arten, eine geteilte Wallet-Liste, Seed-Erzeugung, Saldo-Anzeige, Senden und Empfangen, Zahlungs-QR-Codes, Namensdienst-Abfragen, Netzwerk-RPC, Wortlisten-Validierung und das Berechnen einer Adresse aus gespeichertem Material.

---

## 5. Komponenten

| Verantwortung | Rolle |
|---------------|------|
| Krypto-Datensätze | Felder, Netzwerk-Metadaten, Validierungswarnungen |
| Krypto-Store | Laden, Speichern, Export, Neu-Verschlüsselung bei Wiederherstellung, Merge über ID |
| Backup-Integration | Optionale Krypto-Liste nach Karten |
| Wallet-UI | Bankkarten-/Krypto-Umschalter, Netzwerk-Auswahl, Editor, Aufdecken und Kopieren |
| Lokalisierung | Netzwerknamen und Feld-Labels in jeder unterstützten Sprache |

---

## 6. Security properties

- [ ] Krypto-Datensätze liegen in ihrer eigenen Datensatzmenge, nicht in der Kartenliste oder im Konten-Store.
- [ ] Bitcoin-, Ethereum- und BNB-Datensätze speichern jeweils mit gesetztem Netzwerk und zeigen dieses Netzwerk an.
- [ ] Recovery-Wörter, zusätzliche Passphrase, privater Schlüssel und erweiterter öffentlicher Schlüssel sind im Ruhezustand Chiffretext.
- [ ] E-Mail, Adresse, Memo und Ableitungspfad werden als Klartext angezeigt.
- [ ] Mindestens eines aus Recovery-Wörter, privater Schlüssel oder erweiterter öffentlicher Schlüssel ist erforderlich.
- [ ] Die App erzeugt keine Schlüssel, leitet keine Adressen ab und zeigt keinen Saldo.
- [ ] Backup und Transfer transportieren die Krypto-Liste und verschlüsseln diese Secrets neu.
- [ ] Ein Build vor Wallet ignoriert die Krypto-Liste, ohne seine eigenen Datensätze zu beschädigen.
- [ ] Das Löschen eines Krypto-Datensatzes berührt keine Karten, Konten oder Authenticator-Datensätze.
- [ ] Die Suche entschlüsselt nie ein geheimes Feld.

---

## 7. Risiken und offene Punkte

| Risiko | Minderung |
|------|------------|
| Eine Recovery-Phrase oder ein privater Schlüssel ist das wertvollste Secret in der App | Im Ruhezustand verschlüsseln, standardmäßig maskieren, auf Anfrage aufdecken, nie protokollieren, Puffer löschen |
| Wiederhergestellte Secrets können unter dem Schlüssel eines anderen Geräts verschlüsselt sein | Bei Wiederherstellung neu verschlüsseln; lieber die ganze Liste scheitern lassen als eine partielle schreiben |
| Nutzer könnten Wallet-Funktionen erwarten | UI-Texte stellen nur Speicherung klar; keine Saldo-, Sende- oder Empfangssteuerung |
| Ein Ableitungspfad könnte für einen validierten Pfad gehalten werden | Als vom Nutzer gelieferten Text kennzeichnen; nie eine Adresse ableiten |
| Noch keine stabile Konto-ID | Krypto-Datensätze nutzen ihre eigene ID und hängen nicht von der Konto-Identität ab |

---

## Provenance

Fasst den 2.5.0-Umfang wie geplant zusammen, zusammen mit Bankkarten im selben Wallet-Release. Speicherschlüssel und Quellorte werden unter dem [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
