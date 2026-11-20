# M4 — Zero-Trust-Transfer

| | |
|---|---|
| **Version** | 2.3.0 |
| **Status** | Shipped |
| **Hängt ab von** | M2 (gewrappter Schlüssel), M3 (Merge-Ziel) |
| **Schaltet frei** | M5 / M6 (Backup-Schlüssel-Erweiterung), M7 (Session-Muster) |
| **Thema** | Versiegelter Backup-Container und post-quanten-authentifizierte Transfer-Session |

---

## 1. Ziel

- Gestohlene Backup-Datei: keine Passwörter, Metadaten oder Tresorschlüssel.
- Datei-Backup, Einweg-Freigabe und LAN: ein versiegelter Container.
- Anfragen und Antworten authentifiziert und verschlüsselt; passiver Beobachter sieht vor allem Größen und Timing.
- Gerätesperr-PIN verlässt nie das Gerät.
- Alter Peer abgelehnt, kein schwächeres Protokoll.

M4 vereint drei frühere Pfade — Backup, Einweg-Freigabe, LAN — unter einem Design und einer Bar.

---

## 2. Problem

Vor 2.3.0 teilten die drei Pfade weder Design noch Bar. Vier Lücken:

| Lücke | Nicht akzeptabel, weil |
|-----|----------------------|
| Metadaten außerhalb des Chiffretexts | Kategorien und Titel aus Datei lesbar |
| Container-Schlüssel ohne genug Entropie | Ausgehende Datei muss offline halten |
| Control plane nicht voll versiegelt | LAN-Beobachter lernt zu viel |
| Geräte-Credential als Transfer-ID wiederverwendet | Freigabe darf Gerätesperr-PIN nicht verlangen |

Alte Pfade entfernt; alte Peers abgelehnt.

---

## 3. Design

### 3.1 Versiegelter Backup-Container

Ein Format für Datei und LAN: versionierter Header + authentifizierter Chiffretext über das Ganzdokument. Header: Version, KDF-Parameter, gewrappter Content-Schlüssel — nichts über die Nutzlast.

Inhalt: Konten (Kategorien, Titel, Beschreibungen, Timestamps, Auth-Links), Auth-Datensätze, Listen zukünftiger Typen.

Jedes Geheimnis bleibt unter dem **Content-Schlüssel** versiegelt, zufällig pro Backup; einmalig, danach gelöscht.

**Hierarchie**

```
Passphrase  --memory-hard KDF-->  Wrap-Schlüssel
                                        │
                                        ▼
                                 Content-Schlüssel entpacken  ──►  Dokument
```

- Wrap-Schlüssel nie geschrieben.
- Datei-Passphrase: Nutzerwahl, Mindestlänge; keine Wiederherstellung.
- LAN: Token + Session-PIN; die PIN allein öffnet eine abgefangene Nutzlast nicht.
- Header vollständig authentifiziert.
- KDF-Parameter vor Ausführung begrenzt.
- Falsche Passphrase und Korruption kryptographisch nicht unterscheidbar.
- Legacy-Formate abgelehnt.

### 3.2 Puffer-Disziplin

- Chiffretext → löschbarer Puffer → Neu-Versiegeln → sofortiges Löschen.
- Kein unveränderlicher Text in Backup/Wiederherstellung.
- Ein Owner des Content-Schlüssels nach Öffnung.

### 3.3 Einweg-Freigabe

- Sender wählt Kategorien; zeitlich begrenzter Pairing-Code + frische Session-PIN.
- PIN auf dem Sender-Bildschirm, nicht im Code.
- Empfänger beweist die PIN, holt den Container, führt zusammen; sendet nichts.
- Nutzlast: gewählte Kategorien und Auth an Einträgen darin.
- Einweg sendeseitig: Schreiben während der ganzen Session abgelehnt.
- Einmal-Auslieferung; wiederholte PIN-Fehler schließen das Fenster.
- Nie Gerätesperr-PIN.

### 3.4 Authentifizierte Transfer-Session

Gleiche Rollen und gleiches Setup für Sync und Freigabe: ephemerer ML-KEM-Public-Key, Token+PIN-Nachweis, Richtungsschlüssel, versiegelte Bodies.

**Security properties:**

- High-Entropy-Token, nie übertragen.
- Low-Entropy-PIN, nicht in Session-Schlüsseln.
- Ephemeres Austauschmaterial; Replay abgelehnt.
- Kurze Session, Schlüssel am Ende zerstört.
- Identische Ablehnungen für falschen Token oder PIN.
- Empfänger lehnt Session ohne lokale Sperr-ID ab.
- Explizite Protokollversion; kein Fallback; entfernter Endpunkt abgelehnt.

### 3.5 Benutzeroberfläche

- Zwei Modi Sync und Freigabe hinter der Paywall.
- Session-PIN unter dem Pairing-Code.
- Advertising stoppt bei etablierter Session, Seitenwechsel oder Moduswechsel.
- Freigabe: Kategorie gewählt, Countdown.
- Ergebnis: übertragener Inhalt, nicht lokale Tresorgröße.
- Sync-Scan akzeptiert auch den Freigabe-Code.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| Ein Container für Datei und Transfer | Eine Implementierung, ein Format zu auditieren |
| Memory-hard KDF + Datei-Passphrase | Numerisches Geheimnis reicht offline nicht |
| Token + Session-PIN | Entropie im Token, nicht in der Eingabe |
| Zufälliger Content-Schlüssel pro Backup | Chiffretext-Form pro Datensatz |
| ML-KEM-768 | Post-quantum, Ziel-Bibliotheken |
| PIN bei Pairing bewiesen, nicht Schlüsselmaterial | Schwache PIN darf die Session nicht schwächen |
| Session-PIN pro Freigabe auf dem Sender-Bildschirm | Ersetzt wiederverwendbare Sperr-PIN |
| Pairing und Auslieferung einmalig | Begrenztes Expositions-Fenster |
| Schreiben während der ganzen Freigabe-Session abgelehnt | Sendeseitig einweg |
| Kein Downgrade | Erzwingt entfernten Austausch nicht |
| Entfernte Container-Formate abgelehnt | Schwachen Pfad nicht halten |

Verworfen: Container-Schlüssel aus Session-Schlüsseln ableiten (anderes Design nötig).

---

## 5. Komponenten

| Verantwortung | Rolle |
|----------------|------|
| Container-Dienst | Versiegeln, öffnen, Parameter prüfen, Header authentifizieren |
| Nutzlast-Builder | Neu-Versiegeln vom Tresorschlüssel zum Content-Schlüssel und zurück |
| Passphrasen-Dialoge | Backup-Export / Wiederherstellung |
| Transfer-Dienst | Ankündigen, Session-Lebensdauer, einweg |
| Session-Schicht | Ephemerer Austausch, Pairing-Nachweis, Versiegelung pro Richtung |
| Merge-Dienst | Öffnen, lokal neu verschlüsseln, Zusammenfassung |
| Transfer-UI | Sync, Freigabe, Scan, Fortschritt |

---

## 6. Security properties

**Container**

- [x] Geräteübergreifendes Öffnen nur mit Passphrase; Manipulation abgelehnt.
- [x] Header ohne Klartext-Nutzlast-Metadaten.
- [x] Geheimnisse als Chiffretext im Dokument.
- [x] Kostenparameter vor teurer Arbeit begrenzt.
- [x] Entfernte Formate und fehlerhafte Einträge abgelehnt.

**Wiederherstellung und Transfer**

- [x] Nutzlast: Token **und** Session-PIN.
- [x] Falscher Token und falsche PIN: identisch beobachtbarer Fehler.
- [x] Kategorien, Titel, Geheimnisse abwesend aus Request-/Response-Bodies.
- [x] Wiederhergestellte Geheimnisse unter dem Zielschlüssel neu verschlüsselt.
- [x] Peer ohne aktuelle Version vor der Verbindung abgelehnt.

**Freigabe**

- [x] Session-PIN pro Freigabe; Gerätesperr-PIN nicht akzeptiert.
- [x] Wiederholte PIN-Fehler schließen das Fenster.
- [x] Empfänger kann nicht in den Sender-Tresor schreiben.
- [x] Nutzlast = gewählte Kategorien + verknüpfte Auth.
- [x] Einmal-Auslieferung nach erfolgreichem Abruf.

---

## 7. Risiken und verbleibende Lücken

| Risiko | Status |
|------|--------|
| LAN-Host blockiert Pairing-Fenster | Verfügbarkeits-Belästigung akzeptiert |
| Passphrase-Entropie = Limit für Datei-Backups | Nur Mindestlänge |
| Verlorene Passphrase nicht wiederherstellbar | By design |
| Kurzer Klartext im Speicher beim Backup | Unvermeidlich; Puffer gelöscht |
| Ein Container = ein Wirkungsbereich | Akzeptiert |
| KDF-Kosten auf alten Phones | Parameter für Mid-Tier-Geräte |
| Sync und Freigabe teilen die Session | Eigenschaften decken beide |

---

## Provenance

Abgeleitet vom ausgelieferten Verhalten 2.3.0 und öffentlicher Historie. Wire-Layouts, Feldnamen, Pfade, Statuscodes unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
