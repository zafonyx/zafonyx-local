# M5 — Wallet: Bankkarten

| | |
|---|---|
| **Version** | 2.4.0 |
| **Status** | Planned — Design abgeschlossen, Implementierung nicht gestartet |
| **Hängt ab von** | M3 (Speicher pro Datensatz), M4 (Backup-Schlüssel-Muster) |
| **Schaltet frei** | M6 (Krypto-Datensätze auf derselben Seite) |
| **Thema** | Tresor nach Datensatztyp trennen statt „kinds“ zu Konten hinzuzufügen |

---

## 1. Ziel

Bankkarten eine eigene Section, einen eigenen Datensatztyp, Store und Backup-Schlüssel geben, während der Konten-Store nur Konten enthält. Die getrennten Ziele Passwort-Generator und Sicherheit durch eine **Securities**-Seite ersetzen.

Eine Karte ist kein Konto. Sie hat eine Nummer, einen Inhaber, ein Ablaufdatum, einen Sicherheitscode und eine PIN; legt man diese auf eine Kontenzeile, behandeln Laden, Suche, Sicherheits-Score und Merge Nicht-Passwörter wie Passwörter.

---

## 2. Problem

Der Tresor ist eine Kategorien-Karte von Login-Einträgen. Karten hinzuzufügen würde ein „kind“-Feld und Kartenspalten auf jeden Kontoeintrag erzwingen. Drei Ansätze wurden betrachtet:

| Ansatz | Urteil |
|----------|---------|
| **A — kinds im Konten-Store** | Verworfen. Laden, Suche, Sicherheits-Score, Profilzähler und Merge werden alle kind-bewusst; Kartennummern liegen neben Passwörtern |
| **B — eine geteilte Wallet-Liste mit Typfeld** | Verworfen. Zwei Schemata teilen eine Liste; ein fehlgeschlagenes Karten- und ein fehlgeschlagenes Krypto-Entschlüsseln scheitern als ein Import; jedes Release muss Zeilen tolerieren, die es nicht bearbeiten kann |
| **C — ein Store pro Datensatztyp** | Gewählt. Konten, Authenticator-Einträge, Karten und Krypto-Datensätze behalten je ein Schema und einen Backup-Schlüssel |

C folgt dem Muster, das der Authenticator-Store bereits etabliert hat, und ist damit die risikoärmste Erweiterung.

---

## 3. Design

### 3.1 Navigation und Informationsarchitektur

Ziele in Reihenfolge:

1. **Account** — die bisherige Tresor-Seite, nur Konten. Die Beschriftung wechselt von Vault zu Account. Kategorien, Inline-Bearbeitung, Authenticator-Link und Suche verhalten sich wie bisher.
2. **Wallet** — neue Seite. 2.4.0 zeigt Bankkarten.
3. **Securities** — Passwort-Generator und Konto-Sicherheitszustand auf einer Seite. Generator und Security entfallen als Ziele.
4. **Authenticator** — Desktop behält den Sidebar-Eintrag; Mobile öffnet ihn über Securities.
5. **Transfer**, **Einstellungen** — unverändert.
6. **Profil** — Konto- und Nutzungsinformationen.

Mobile Bottom-Navigation: Account, Wallet, Securities, Transfer, Einstellungen.

- Der Authenticator bleibt sein eigener Store und wird nicht in Securities zusammengeführt.

### 3.2 Konten-Store unverändert

Der Konten-Store bleibt eine Kategorien-Karte von Login-Einträgen: ein Titel, das Passwort als Chiffretext, eine optionale Beschreibung, ein Zeitpunkt der letzten Aktualisierung und eine optionale Authenticator-Referenz.

Kein kind-Feld. Keine Kartennummer, kein Sicherheitscode, keine PIN, kein privater Schlüssel und keine Recovery-Wörter auf einem Konto. Logins für Zahlungsdienste bleiben Konten.

Sicherheitszustand und der Passwort-Zähler im Profil lesen weiterhin nur den Konten-Store. Eine Karte darf weder den Score noch die Passwort-Summe verändern.

Eine stabile Konto-ID bleibt für dieses Release außerhalb des Umfangs.

### 3.3 Bankkarten-Datensätze

Karten liegen in einer eigenen flachen Liste — ohne Kategorien.

Ein Kartendatensatz enthält eine eigene ID, ein Anzeige-Label, einen optionalen Inhabernamen, die Marke, die Kartennummer, die letzten vier Ziffern zur Anzeige, ein optionales Ablaufdatum, einen optionalen Sicherheitscode, eine optionale Karten-PIN, optionale Notizen und einen Zeitpunkt der letzten Aktualisierung.

**Kartennummer, Sicherheitscode und Karten-PIN sind Chiffretext.** ID, Label, Inhabername, Marke, letzte vier Ziffern, Ablaufdatum, Notizen und Zeitstempel sind vertrauliche Metadaten. Der gespeicherte Wert der letzten vier Ziffern wird beim Speichern abgeleitet und enthält nie die vollständige Nummer.

Validierung:

- Kartennummer: nur Ziffern, längenbegrenzt. Ein Prüfsummen-Fehler ist eine Warnung, keine Sperre.
- Sicherheitscode und Karten-PIN, falls vorhanden: kurze Ziffernfolgen, längenbegrenzt.
- Der gespeicherte Wert der letzten vier Ziffern wird bei jedem Speichern oder Neu-Verschlüsseln der Nummer neu berechnet. Ein wiederhergestellter Wert, der nicht zur entschlüsselten Nummer passt, wird nicht vertraut.

Die Listenzeile zeigt Label, Marke, maskierte Nummer und Ablaufdatum. Vollständige Nummer, Sicherheitscode und PIN bleiben maskiert, bis sie aufgedeckt werden. Kopieren läuft über den Clipboard-Service: Nummer als primäre Aktion, Sicherheitscode nur, wenn vorhanden.

Kein Authenticator-Link auf einer Karte. Kein Karten-Scannen, keine Issuer-Abfrage und keine Netzwerk-Tokenisierung. Vorschlags-Label wenn leer: Marke plus letzte vier Ziffern.

### 3.4 Verschlüsselung

Tresorschlüssel und denselben Authenticated-Encryption-Dienst wie für Passwörter und Authenticator-Secrets wiederverwenden:

- Karte: Nummer, Sicherheitscode, PIN.
- Konto: nur Passwort, unverändert.

Regeln:

- Der Tresorschlüssel bleibt in der Hardware- oder OS-Schlüsselschicht.
- Nur zum Aufdecken, Bearbeiten, Kopieren oder Neu-Verschlüsseln bei der Wiederherstellung entschlüsseln.
- Entschlüsselte Bytes nach der Nutzung löschen.
- Nie eine Kartennummer, einen Sicherheitscode oder eine PIN protokollieren.
- Bei der Wiederherstellung jedes vorhandene Secret mit dem Container-Schlüssel entschlüsseln und mit dem lokalen Schlüssel neu verschlüsseln. Ein fehlgeschlagenes Secret lässt die Liste scheitern; nie eine partielle Kartenliste schreiben.
- Beim Laden ein fehlgeschlagenes Secret nicht durch einen leeren Wert ersetzen; es belassen und als unlesbar anzeigen.
- Leere optionale Secrets werden weggelassen, nicht als leere Chiffretexte gespeichert.

### 3.5 Backup und Transfer

- Die Backup-Nutzlast behält das Konto-Dokument und die Authenticator-Liste und kann eine Kartenliste hinzufügen.
- Eine leere Kartenliste wird weggelassen.
- Wiederherstellungs-Reihenfolge: Konten, dann Authenticator-Einträge, dann Karten.
- Merge gleicht nur über die ID ab: dieselbe ID behält die neuere Aktualisierungszeit; eine unbekannte ID wird angehängt; Karten werden nie über das Label abgeglichen; unbekannte Felder einer Karte bleiben erhalten.
- Ein älterer Build, der eine neuere Datei importiert, führt Konten und Authenticator-Einträge zusammen und ignoriert die Kartenliste. Karten synchronisieren nur zwischen Builds, die sie kennen; Nutzer werden daher angehalten, jedes gekoppelte Gerät zu aktualisieren, bevor sie sich auf Wallet-Einträge verlassen.
- Eine unbekannte Datensatzliste wird nie in die Kontodaten übernommen.

### 3.6 Wallet-Seite

Der Authenticator-Seite folgen, nicht der Inline-Kontenzeile:

- Kopfzeilen-Titel Wallet.
- Hinzufügen öffnet einen leeren Karten-Editor.
- Liste, Detail und Editor für einen Datensatz.
- Die Suche filtert Label, Inhabername, Marke, letzte vier Ziffern und Ablaufdatum; sie entschlüsselt die Nummer **nicht**.
- Löschen entfernt nur die Karte; es berührt weder Konten noch Authenticator-Datensätze.

### 3.7 Securities-Seite

Ein Ziel, zwei Blöcke in einem Scroll (oder zwei Segmente, wenn ein Telefon zu kurz ist):

1. **Generator** — der bisherige Passwort-Generator; den mobilen Authenticator-Link behalten.
2. **Security** — der bisherige Zustandsbericht (Score, schwach, wiederverwendet, alt); liest weiterhin nur den Konten-Store; das Aufrufen eines Problems öffnet den betreffenden Kontoeintrag.

Generator und Security existieren nicht mehr als Ziele; beide erscheinen nur innerhalb von Securities. Der Authenticator behält seine eigene Route, sodass keine Seite eines der beiden ohne das andere zeigt.

Die Konto-Schnellsuche bleibt nur auf Konten beschränkt. Karten werden aus Wallet kopiert.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| Separater Karten-Store | Ein Schema, eine Fehlerdomäne, unabhängiger Merge und Backup-Schlüssel |
| Konten-Store bleibt nur für Konten | Sicherheits-Score, Suche und Merge behalten ihre bestehende Bedeutung |
| Maskierte Anzeige, Aufdecken auf Anfrage | Eine Kartenliste am Bildschirm ist das Hauptrisiko durch Schulterblicken |
| Nur letzte vier Ziffern in der Liste | Genug, um eine Karte zu erkennen, ohne die Nummer preiszugeben |
| Prüfsummen-Fehler ist eine Warnung | Eine gültige, aber ungewöhnliche Nummer darf nicht unspeicherbar sein |
| Unbekannte Felder eines Datensatzes erhalten | Ein Feld eines neueren Clients darf nicht durch ein älteres Speichern entfernt werden |

Verworfen: ein kind-Feld auf Konten, eine geteilte Wallet-Liste, das Speichern einer Kartennummer im Klartext sowie Karten-Scannen oder Netzwerk-Tokenisierung in diesem Release.

---

## 5. Komponenten

| Verantwortung | Rolle |
|---------------|------|
| Kartendatensätze | Felder, Validierung, Ableitung der letzten vier Ziffern, Erhalt unbekannter Felder |
| Karten-Store | Laden, Speichern, Export, Neu-Verschlüsselung bei Wiederherstellung, Merge über ID |
| Backup-Integration | Optionale Kartenliste in der Nutzlast, Wiederherstellungs-Reihenfolge |
| App-Navigation | Ziele Account / Wallet / Securities und Index-Zuordnung |
| Wallet-UI | Liste, Detail, Editor, Aufdecken und Kopieren |
| Securities-UI | Beherbergt Generator und Sicherheitsbericht |
| Lokalisierung | Neue Zeichenketten in jeder unterstützten Sprache |

---

## 6. Security properties

- [ ] Das Konto-Ziel ist mit Account beschriftet und bearbeitet nur Kontodatensätze.
- [ ] Generator und Security sind ein Securities-Ziel; der Authenticator bleibt erreichbar.
- [ ] Karten liegen in ihrer eigenen Datensatzmenge, nicht im Konten-Store.
- [ ] Nummer, Sicherheitscode und PIN sind Chiffretext; Listen zeigen nur die letzten vier Ziffern.
- [ ] Backup und Transfer transportieren die Kartenliste und verschlüsseln Karten-Secrets neu.
- [ ] Das Konto-Merge-Verhalten ist unverändert; Sicherheits-Score und Passwort-Zähler ignorieren Karten.
- [ ] Ein Build vor Wallet kann weiterhin Konten und Authenticator-Einträge aus einer Datei importieren, die auch Karten enthält.
- [ ] Das Löschen einer Karte berührt keine Konten oder Authenticator-Datensätze.
- [ ] Die Suche entschlüsselt nie eine Kartennummer.
- [ ] Ein älterer Build ignoriert die Kartenliste, ohne sie neu zu schreiben.

---

## 7. Risiken und offene Punkte

| Risiko | Minderung |
|------|------------|
| Karten-Metadaten (Label, Inhaber, letzte vier Ziffern, Ablaufdatum) liegen im Klartext vor | Akzeptiert, gleiches Modell wie Eintragstitel; Secrets sind verschlüsselt |
| Ein Wiederherstellungsfehler könnte unbekannte zukünftige Felder verwerfen | Unbekannte Felder erhalten; die Liste nie aus einem partiellen Modell neu aufbauen |
| Ältere Clients ignorieren die Kartenliste stillschweigend | Release-Hinweis: alle gekoppelten Geräte aktualisieren, bevor man sich auf Wallet verlässt |
| Navigations-Index-Wiederverwendung nach Entfernen von Generator / Security | Gespeicherten Index zuordnen oder zurücksetzen |
| Noch keine stabile Konto-ID | Karten nutzen ihre eigene ID und hängen nicht von der Konto-Identität ab |

---

## Provenance

Fasst den 2.4.0-Umfang wie geplant zusammen. Speicherschlüssel, Quellorte und interne IDs werden unter dem [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
