# Bedrohungsmodell

Gegen wen sich Zafonyx Local verteidigt, welche Assets es schützt, wo Vertrauensgrenzen verlaufen und was es bewusst nicht abdeckt.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); geplante Punkte gekennzeichnet |
| **Claim-Kennungen** | `THR-nn` |
| **Methode** | Asset-basiertes Modell mit STRIDE-Kategorien pro Vertrauensgrenze |

Zusammenfassung für Reviews, kein Ersatz für Ihre eigene Bewertung. Bei Widerspruch zwischen diesem Dokument und [offene Fragen](open-questions.md) gilt die Einschränkung.

---

## 1. Assets

| Asset | Bedeutung | Ort |
|-------|------------|----------|
| Tresorgeheimnisse | Login-Passwörter, Authenticator-Seeds, SSH-Private-Keys, API-Key-Geheimnisse, Private Keys von Schlüsselpaaren, Passkey-Private-Keys, Kartengeheimnisse (Planned), Krypto-Recovery-Material (Planned) | Chiffretext auf Festplatte; Klartext nur in löschbarem Puffer bei Offenlegung |
| Tresor-Metadaten | Kategorien, Titel, Notizen, Benutzernamen, Host-Ziele, API-Endpunkte, öffentliche Schlüssel, Zähler | Vertraulich; in Backup versiegelt |
| Tresorschlüssel | 32 Bytes, öffnet alles | Nie im Ruhezustand unverpackt; Freigabe nach Präsenz |
| Geräte-Credential | Entsperrt App; kann PIN-Kopie versiegeln | Nie übertragen, nie Transfer-Credential |
| Backup-Passphrase | Einziger Schlüssel zu Off-Device-Container | Nur Nutzer; kein Escrow |
| Pairing-Token | Transfer-Session-Entropie | Lokal angezeigt, nie übertragen |
| Passkey-Private-Keys | Auth gegen vertrauenswürdige Parteien | Im Ruhezustand als Chiffretext; Klartext nur beim Signieren |
| SSH-Agent-Freigaben | Gemerkte Freigaben für eine Prozesslebensdauer | Nur im Speicher; verworfen, wenn der Tresor gesperrt oder der Agent ausgeschaltet wird |
| Lokale Autofill-Kopie (Apple) | Login-Felder, die die System-Autofill-Erweiterung anbieten darf | Versiegelt unter zweckabgeleitetem Schlüssel auf dem Gerät; gelöscht, wenn der Tresor gesperrt oder Autofill ausgeschaltet wird |
| Berechtigungsstatus | Entsperrte kostenpflichtige Flächen | Plattform-Store oder für den Single-Machine-Build der Zahlungsdienst des Anbieters; niemals Tresordaten |

**`THR-01`** Vertraulichkeit eines Geheimnisses umfasst seine Metadaten. Ein Kategoriename oder Titel ist so vertraulich wie das Nachbarpasswort.

---

## 2. Vertrauensgrenzen

```
┌──────────────────────────────────────────────────────────┐
│ Gerät                                                    │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ Anwendungsprozess        │   │ Sicherheitsgrenze   │  │
│  │  Tresorschlüssel (RAM)   │──►│  nicht exportierbar │  │
│  │  Geheimnis-Puffer        │   │  Wrap-Schlüssel     │  │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Lokaler Speicher         │                            │
│  │  Chiffretext · Wrap      │                            │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ nicht vertrauenswürdiges Netz      │ Store / Zahlungsdienst
            ▼                                   ▼
   gekoppelter Peer / LAN-Beobachter     Kauf-Berechtigung
```

| Grenze | Überschreiten erfordert | Fehler setzt frei |
|----------|-------------------|-----------------|
| Nutzer → App | Biometrie, Geräte-Credential oder Anwendungs-PIN | Tresor für Session entsperrt |
| App → Sicherheitsgrenze | Schlüssel-Operation, nie Export | Nichts: Wrap-Schlüssel nicht lesbar |
| App → lokaler Speicher | Nichts; jeder Nutzer-Prozess kann Dateien lesen | Nur Chiffretext und Wrap |
| App → Netzwerk | Vom Nutzer gestarteter Transfer oder Update-, Bestell- oder Berechtigungsaufruf des Single-Machine-Builds | Versiegelte Einmal-Payload; Versions- oder Berechtigungsabfrage oder Bestellmetadaten |
| App → Plattform-Store oder Zahlungsdienst | Kauf oder Wiederherstellung | Berechtigung; keine Tresordaten |

---

## 3. Angreifer und Abdeckung

| # | Angreifer | Fähigkeit | Abgedeckt? | Wie |
|---|-----------|------------|----------|-----|
| **`THR-02`** | Gelegenheitsdieb | Gerät oder App-Daten-Kopie; keine Credentials | Ja, Stufen A–C | Wrap ohne Präsenz unmöglich |
| **`THR-03`** | Malware gleicher Nutzer | Liest Dateien; öffnet UI nicht | Ja, A–C | Freigabe erfordert Geste |
| **`THR-04`** | Offline PIN-Level-Angreifer | Profilkopie, PIN-Brute-Force | **Teilweise** | Teurer Wrap; kurze PIN schwach |
| **`THR-05`** | LAN-Beobachter beim Pairing | Sieht Pakete | Ja | Post-quanten-Handshake; versiegelte Bodies; Token nie übertragen |
| **`THR-06`** | Böswilliger Freigabe-Empfänger | Gültiger Code + PIN | Ja | Einweg; Schreiben abgelehnt |
| **`THR-07`** | Dieb gestohlener Backups | Container ohne Passphrase | Ja, nach Passphrase-Entropie | Ganzdokument versiegelt; KDF begrenzt |
| **`THR-08`** | Peer erzwingt schwachen Austausch | Altes Protokoll, Replay | Ja | Versions-Gate; kein Fallback |
| **`THR-09`** | Nutzer-Prozess während Krypto-Operation | Injektion, Hooking | **Nein** | Restrisiko; §5 |
| **`THR-10`** | Über-die-Schulter-Schauen | Screenshot/Foto | Teilweise | Maskierung, bedarfsweises Einblenden, Aufnahme-Blockierung wo OS erlaubt |
| **`THR-11`** | Clipboard-Beobachter | Manager, OS-Historie | Teilweise | Einzelner Kopierpfad, begrenztes Löschen pro Typ, Löschen bei Rückkehr zur App, Clipboard-Aus-Schalter; Plattform-Historie bereinigt wo erlaubt, und Armed Delivery unter Windows tippt das Geheimnis, ohne das Clipboard zu beschreiben |
| **`THR-12`** | Kompromittiertes OS/Hypervisor | Speicher- und I/O-Kontrolle | **Nein** | Außerhalb des App-Umfangs |
| **`THR-14`** | Lokaler Prozess fordert eine SSH-Signatur an | Läuft als angemeldeter Nutzer; bittet den SSH-Agent zu signieren | Ja, abhängig vom Tresorzustand | Tresor muss entsperrt sein; jede Anfrage verlangt eine Freigabe in der App und bestätigt die Identität mit OS-/Geräteauthentifizierung wo verfügbar; gemerkte Freigabe nur im Speicher bis zur Sperre; optionale Hosts am Eintrag begrenzen, welche Server den Schlüssel erhalten; Schlüssel wird nur zum Signieren verwendet und danach gelöscht |
| **`THR-15`** | Bösartige App oder Website fordert Password Autofill an | Präsentiert dem System-Autofill-Provider eine Website- oder App-Identität | Teilweise | Nur Login-Einträge mit passender Website oder gebundener App werden angeboten; der System-Provider liefert das Ausfüllen; Nutzerpräsenz ist erforderlich; kein Clipboard; Sperren des Tresors stoppt Fills; gespoofte Web-Domains werden nicht über die Browser-Allowlist hinaus vertraut, und mehrteilige Public Suffixes matchen nur exakt |

---

## 4. STRIDE-Zusammenfassung

| Kategorie | Beispiel | Kontrolle |
|----------|---------|---------|
| Vortäuschung | Gefälschter Peer beim Pairing | Token + Session-PIN; identische Ablehnungen |
| Manipulation | Backup-Header oder Transfer-Body | Authentifizierter Header; Bodies pro Richtung; Änderung abgelehnt |
| Abstreitbarkeit | — | N/A: keine Server-Aktion, die den Tresor berührt |
| Informationspreisgabe | Backup-Metadaten; Geheimnisse in Logs | Metadaten versiegelt; Byte-Puffer; keine Inhalte in Logs |
| Denial of Service | Böswilliger KDF-Header; Pairing-Fenster-Flooding | Begrenzte Parameter; Squatting als Verfügbarkeits-Belästigung akzeptiert |
| Rechteausweitung | Wrap lesen; stilles Passkey-Signieren | Nicht exportierbarer Schlüssel; Präsenz; kein stiller Pfad |

---

## 5. Restrisiko

Akzeptiert, dokumentiert, nicht als Defekt behandelt.

| Risiko | Umfang | Warum akzeptiert |
|------|-------|--------------|
| Kompromittierter Live-Prozess während Krypto-Operation | Alle Plattformen | Wrap härter gegen Offline-Kopien und ruhenden Speicher, nicht gegen beobachtete Ausführung; Release-Builds starten unter angehängtem Debugger nicht, was dies verengt, aber nicht schließt |
| Stufe E (nur PIN) hält offline nur durch KDF-Kosten | Ohne Hardware | Setup-Bildschirm sagt das |
| Keine Chip-Stufe auf Linux (Planned) | Linux | Bekannte Lücke; Hardware-Behauptung begrenzt |
| Backup-Passphrase-Entropie = Nutzerverantwortung | Dateien | Nur Mindestlänge |
| Verlorene Passphrase nicht wiederherstellbar | Backups | By design: kein Escrow, kein Wiederherstellungsdienst, keine Hintertür |
| Verlust eines hardware-gebundenen Schlüssels (Windows Hello entfernt, TPM geleert oder Profil verschoben) kann den Tresor auf diesem PC unöffnbar machen | Hardware-gebundene Plattformen | Aus exportiertem Backup wiederherstellen oder von einem anderen Gerät synchronisieren; keine Anbieter-Wiederherstellung |
| LAN-Host blockiert Pairing-Fenster | LAN | Verfügbarkeits-Belästigung; keine Vertraulichkeit |
| Klartext-Metadaten auf Gerät | Lokaler Speicher | Wie Titel-Modell; Geheimnisse verschlüsselt |
| Kompromittiertes OS schlägt alles oben | Alle | Keine App-Kontrolle überlebt |

**`THR-13`** Jede Behauptung hier gilt für ruhende Daten und Netzwerktransport. Keine überlebt kompromittiertes OS oder live injizierten Prozess.

---

## 6. Abdeckung nach Meilenstein

| Meilenstein | Geschlossene oder verringerte Bedrohung |
|-----------|--------------------------|
| M0 | Basis: lokaler Tresor, Verschlüsselung pro Geheimnis, PIN-Lock |
| M1 | Geheimnis-Lebensdauer im Speicher, Clipboard, Crash-Dumps |
| M2 | Schlüsseldatei-Diebstahl und Malware ohne Präsenz (`THR-02`, `THR-03`) |
| M3 | Ganzdokument-Korruption und Teilwrites; transaktionale Integrität |
| M4 | Backup- und Transfer-Vertraulichkeit, Downgrade, Replay (`THR-05`–`THR-08`) |
| 2.3.4 (Shipped) | Password Autofill: Lebenszyklus der lokalen Kopie, Sperr-Gate, Seiten- und App-Abgleich |
| 2.3.8 (Shipped) | Feldisolierung der Tresoreintragstypen; Speicherung von SSH-Private-Keys und Freigabe pro Signieranfrage (`THR-14`) |
| M7 (2.4.0) | Passkey-Speicherung, verschlüsselte private Schlüssel, präsenzgesteuerte Assertion |
| M5–M6 (Planned) | Wallet-Datensatz-Isolation; Bankkarten- und Krypto-Recovery-Geheimnisse |

---

## 7. Eine Behauptung lesen

- Eine Behauptung benennt die Eigenschaft, nicht den Mechanismus. Mechanismus zur Entscheidung → schriftliche Vereinbarung — [Zusicherung](assurance.md#6-nachweise-unter-nda).
- Nicht genannte Plattform → Behauptung deckt sie nicht.
- „Hardware-versiegelt“ = Umfang vier Plattformen in [Kryptographie §3](cryptography.md#3-schlüssel-verwahrungsstufen).
- Dokumentation wirkt stärker als dieser Abschnitt → melden, nicht maximale Lesart annehmen.

---

## Provenance

Konsolidiert veröffentlichtes Bedrohungsmaterial aus Meilensteinen — [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problem),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-ziel), [M7](milestones/m7-passkeys.md),
[offene Fragen §4](open-questions.md#4-wie-man-hier-eine-sicherheitsbehauptung-liest)
— und Invarianten in [00-Übersicht §3](milestones/00-overview.md#3-übergreifende-invarianten).
Keine internen Bedrohungsmodell-Artefakte zitiert oder reproduziert.
