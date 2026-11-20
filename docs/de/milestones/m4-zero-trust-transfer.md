# M4 — Zero-trust transfer

| | |
|---|---|
| **Release** | 2.3.0 |
| **Status** | Shipped |
| **Depends on** | M2 (wrapped key), M3 (merge target) |
| **Unlocks** | M5 / M6 (backup key extension), M7 (session patterns) |
| **Theme** | Versiegelter Backup-Container und post-quanten-authentifizierte Transfer-Session |

---

## 1. Ziel

- Gestohlene Backup-Datei: keine Passwörter, Metadaten oder Tresorschlüssel.
- Datei-Backup, Einweg-Freigabe und LAN: ein versiegelter Container.
- Anfragen und Antworten authentifiziert und verschlüsselt; passiver Beobachter sieht vor allem Größen und Timing.
- Gerätesperr-PIN verlässt nie das Gerät.
- Alter Peer abgelehnt, kein schwächeres Protokoll.

M4 vereint drei frühere Pfade — Backup, Einweg-Share, LAN — unter einem Design und einer Bar.

---

## 2. Problem

Vor 2.3.0 teilten die drei Pfade weder Design noch Bar. Vier Lücken:

| Gap | Unacceptable because |
|-----|----------------------|
| Metadaten außerhalb Ciphertext | Kategorien und Titel aus Datei lesbar |
| Container-Key ohne genug Entropie | Ausgehende Datei muss offline halten |
| Control plane nicht voll versiegelt | LAN-Beobachter lernt zu viel |
| Device credential als Transfer-ID wiederverwendet | Share darf Gerätesperr-PIN nicht verlangen |

Alte Pfade entfernt; alte Peers abgelehnt.

---

## 3. Design

### 3.1 Sealed backup container

Ein Format für Datei und LAN: versionierter Header + authentifizierter Ciphertext über Ganzdokument. Header: Version, KDF-Parameter, gewrappter Content key — nichts über Payload.

Inhalt: Konten (Kategorien, Titel, Beschreibungen, Timestamps, Auth-Links), Auth-Datensätze, Listen zukünftiger Typen.

Jedes Geheimnis bleibt unter **Content key** versiegelt, zufällig pro Backup; einmalig, danach gelöscht.

**Hierarchy**

```
passphrase  --memory-hard KDF-->  wrap key
                                        │
                                        ▼
                                 content key unwrap  ──►  document
```

- Wrap key nie geschrieben.
- Datei-Passphrase: Nutzerwahl, Mindestlänge; keine Recovery.
- LAN: Token + Session PIN; PIN allein öffnet abgefangene Payload nicht.
- Header vollständig authentifiziert.
- KDF-Parameter vor Ausführung bounded.
- Falsche Passphrase und Korruption kryptographisch nicht unterscheidbar.
- Legacy-Formate abgelehnt.

### 3.2 Buffer discipline

- Ciphertext → löschbarer Puffer → re-seal → sofortiges Clear.
- Kein unveränderlicher Text in Backup/Restore.
- Ein Owner des Content key nach Öffnung.

### 3.3 One-way sharing

- Sender wählt Kategorien; zeitlich begrenzter Pairing-Code + frische Session PIN.
- PIN auf Sender-Screen, nicht im Code.
- Empfänger beweist PIN, holt Container, merged; sendet nichts.
- Payload: gewählte Kategorien und Auth an Einträgen darin.
- Einweg sendeseitig: Schreiben ganze Session abgelehnt.
- One-shot delivery; wiederholte PIN-Fehler schließen Fenster.
- Nie Gerätesperr-PIN.

### 3.4 Authenticated transfer session

Gleiche Rollen und Setup für Sync und Share: ephemerer ML-KEM Public Key, Token+PIN-Proof, Richtungsschlüssel, versiegelte Bodies.

**Security properties:**

- High-entropy Token, nie übertragen.
- Low-entropy PIN, nicht in Session-Keys.
- Ephemeres Austauschmaterial; Replay abgelehnt.
- Kurze Session, Keys am Ende zerstört.
- Identische Ablehnungen für falschen Token oder PIN.
- Empfänger lehnt Session ohne lokale Lock-ID ab.
- Explizite Protokollversion; kein Fallback; entfernter Endpoint abgelehnt.

### 3.5 User interface

- Zwei Modi Sync und Share hinter Paywall.
- Session PIN unter Pairing-Code.
- Advertising stoppt bei etablierter Session, Seitenwechsel oder Moduswechsel.
- Share: Kategorie gewählt, Countdown.
- Ergebnis: übertragener Inhalt, nicht lokale Tresorgröße.
- Sync-Scan akzeptiert auch Share-Code.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Ein Container für Datei und Transfer | Eine Implementierung, ein Format zu auditieren |
| Memory-hard KDF + Datei-Passphrase | Numerisches Secret reicht offline nicht |
| Token + Session PIN | Entropie im Token, nicht in Eingabe |
| Zufälliger Content key pro Backup | Ciphertext-Form pro Datensatz |
| ML-KEM-768 | Post-quantum, Ziel-Bibliotheken |
| PIN bei Pairing bewiesen, nicht Key-Material | Schwache PIN darf Session nicht schwächen |
| Session PIN pro Share auf Sender-Screen | Ersetzt wiederverwendbare Lock-PIN |
| Pairing und Delivery einmalig | Begrenztes Exposure-Fenster |
| Schreiben ganze Share-Session abgelehnt | Sendeseitig einweg |
| Kein Downgrade | Erzwingt entfernten Austausch nicht |
| Entfernte Container-Formate abgelehnt | Schwachen Pfad nicht halten |

Verworfen: Container-Key aus Session-Keys ableiten (anderes Design nötig).

---

## 5. Components

| Responsibility | Role |
|----------------|------|
| Container service | Seal, open, validate params, authenticate header |
| Payload builder | Re-seal from vault key to content key and back |
| Passphrase dialogues | Backup export / restore |
| Transfer service | Advertise, session lifetime, one-way |
| Session layer | Ephemeral exchange, pairing proof, per-direction seal |
| Merge service | Open, re-encrypt locally, summary |
| Transfer UI | Sync, share, scan, progress |

---

## 6. Security properties

**Container**

- [x] Cross-device open nur mit Passphrase; Tampering abgelehnt.
- [x] Header ohne Klartext-Payload-Metadaten.
- [x] Geheimnisse ciphertext im Dokument.
- [x] Cost-Parameter vor teurer Arbeit bounded.
- [x] Entfernte Formate und Malformed Entries abgelehnt.

**Restore and transfer**

- [x] Payload: Token **und** Session PIN.
- [x] Falscher Token und falsche PIN: identisch beobachtbarer Fehler.
- [x] Kategorien, Titel, Geheimnisse absent aus Request/Response-Bodies.
- [x] Restored secrets re-encrypted unter Zielschlüssel.
- [x] Peer ohne aktuelle Version vor Connect abgelehnt.

**Sharing**

- [x] Session PIN pro Share; Gerätesperr-PIN nicht akzeptiert.
- [x] Wiederholte PIN-Fehler schließen Fenster.
- [x] Empfänger kann nicht in Sender-Tresor schreiben.
- [x] Payload = gewählte Kategorien + verknüpfte Auth.
- [x] One-shot delivery nach erfolgreichem Fetch.

---

## 7. Risks and residual gaps

| Risk | Status |
|------|--------|
| LAN-Host blockiert Pairing-Fenster | Verfügbarkeits-Belästigung akzeptiert |
| Passphrase-Entropie = Limit für Datei-Backups | Nur Mindestlänge |
| Verlorene Passphrase unrecoverable | By design |
| Kurzer Klartext im Speicher beim Backup | Unvermeidlich; Puffer gelöscht |
| Ein Container = ein Blast radius | Akzeptiert |
| KDF-Kosten auf alten Phones | Parameter für Mid-Tier-Geräte |
| Sync und Share teilen Session | Properties decken beide |

---

## Provenance

Abgeleitet vom shipped Verhalten 2.3.0 und öffentlicher Historie. Wire-Layouts, Feldnamen, Pfade, Statuscodes unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.