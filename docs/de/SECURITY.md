# Sicherheitsrichtlinie

Wie Sie eine Schwachstelle in Zafonyx Local melden, was im Umfang liegt und was nach der Meldung geschieht.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | Versionen 2.0 bis 2.4.1 |
| **Alternative** | Wenn der private Kanal nicht verfügbar ist, öffnen Sie ein minimales Issue mit der Bitte um einen privaten Kontakt — ohne technische Details |

---

## Schwachstelle melden

Melden Sie vertraulich über **GitHub Private Vulnerability Reporting** in diesem Repository:

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Dieser Kanal ist nur für Sie und die Maintainer sichtbar. Öffnen Sie kein öffentliches Issue, keinen öffentlichen
Pull Request und keinen Social-Media-Beitrag, der eine vermutete Schwachstelle beschreibt.

### Was beizufügen ist

- Die Plattform und die App-Version, unter der Sie das Problem beobachtet haben.
- Eine Beschreibung der betroffenen Sicherheitseigenschaft, nicht eine vollständige Exploit-Kette.
- Reproduktionsschritte, die ausreichen, um das Verhalten zu bestätigen.
- Ob Sie den Fund bereits an andere weitergegeben haben.

### Was nicht beizufügen ist

- Echte Tresorinhalte, Passwörter, Einmalcode-Seeds, private Schlüssel oder Wiederherstellungswörter.
- Ihre eigenen Geräteanmeldedaten oder eine Kopie Ihres Tresors.
- Personenbezogene Daten anderer Personen als Sie selbst.

Reproduzieren Sie gegen einen Tresor, den Sie zu Testzwecken angelegt haben. Wenn ein Proof of Concept ein Geheimnis braucht, verwenden Sie einen Wegwerfwert.

---

## Umfang

**Im Umfang**

- Kryptographisches Design: Verwahrung des Tresorschlüssels, Verschlüsselung pro Geheimnis, Schlüsselableitung, der
  versiegelte Backup-Container.
- Lokale ruhende Daten: der Tresor-Speicher, der Wrap-Datensatz und alles, was nach Sperren,
  Zurücksetzen oder Deinstallation auf der Festplatte bleibt.
- Backup, Wiederherstellung, Einweg-Freigabe und LAN-Transfer, einschließlich Protokoll-Downgrade und Replay.
- Geheimnishandhabung in der laufenden App: Puffer, Zwischenablage, Logs, Absturzberichte, Bildschirmaufnahme.
- Tresoreintragstypen und der SSH-Agent: Feldisolierung, Speicherung privater Schlüssel, Host-Begrenzung,
  Freigabe pro Anfrage und Löschen aus dem Arbeitsspeicher.
- Password Autofill: Seiten- und App-Abgleich, die versiegelte Apple-Autofill-Kopie und das
  Sperr-Gate-Verhalten.
- Der Passkey-Plattform-Authenticator-Pfad: Credential-Speicherung, Erstellung, Assertion und das
  User-Presence-Gate.
- Alles, was einem Prozess unter demselben Benutzer Tresorinhalte ohne Nutzerpräsenz ermöglicht, auf einer Plattform, auf der die hardware-gestützte Stufe beansprucht wird.

**Außerhalb des Umfangs**

- Ein kompromittiertes Betriebssystem, ein gerootetes oder jailbreaktes Gerät mit laufender App oder Code,
  der während einer kryptographischen Operation in die App injiziert wird. Das ist ein genanntes Restrisiko, kein
  Defekt — siehe [Bedrohungsmodell](threat-model.md).
- Physische Angriffe auf ein entsperrtes Gerät oder ein Gerät mit bekanntem Credential.
- Verfügbarkeits-Belästigung im LAN, solange ein Pairing-Fenster offen ist, ohne Vertraulichkeits-
  auswirkung. Das ist ein akzeptiertes Risiko — siehe [offene Fragen](open-questions.md).
- Schwachstellen in Drittanbieter-Bibliotheken oder Plattform-SDKs. Melden Sie diese upstream; sagen Sie uns nur
  Bescheid, wenn unsere Nutzung der Bibliothek eine separate Auswirkung erzeugt.
- Fehlende Features, einschließlich fehlendem Cloud-Sync, Anbieter-Kontowiederherstellung, Web-Formular-
  Autofill unter Windows oder serverseitiger Lizenzdurchsetzung. Das ist beabsichtigt oder dokumentierte
  Lücken, keine Defekte.
- Befunde, die Modifikation des App-Bundles, erneutes Signieren oder Deaktivieren von OS-Schutzmechanismen erfordern.

---

## Sicherer Hafen

Wir werden keine rechtlichen Schritte einleiten und Sie nicht bei einer Plattform melden für Security Research,
das:

- innerhalb des obigen Umfangs bleibt,
- Konten, Geräte und Tresore nutzt, die Ihnen gehören oder die Sie testen dürfen,
- Datenschutzverletzungen, Datenzerstörung und Dienstverschlechterung vermeidet,
- uns angemessene Zeit zur Behebung vor öffentlicher Offenlegung gibt und
- keine Daten über das zum Nachweis des Befunds nötige Minimum hinaus exfiltriert.

Wenn Sie unsicher sind, ob Ihre Forschung in diese Erklärung fällt, fragen Sie zuerst über den
privaten Kanal.

---

## Was Sie erwarten können

Ziele, keine vertraglichen Zusagen. Ratifiziert am 2026-10-28; jährlich überprüft.

| Phase | Ziel |
|-------|------|
| Eingangsbestätigung der Meldung | 5 Werktage |
| Erste Bewertung und Schweregrad | 10 Werktage |
| Fix oder Milderungsplan bei bestätigtem Problem | 30 Tage bei hoher Schwere |
| Koordinierte öffentliche Offenlegung | Nach Vereinbarung, normalerweise 90 Tage nach der Meldung |

Wir teilen Ihnen mit, wenn ein Ziel verfehlt wird, und warum. Wir nennen Sie im Advisory, sofern Sie
nicht um Anonymität bitten.

Advisories werden über GitHub Security Advisories in diesem Repository veröffentlicht; ein CVE wird
beantragt, wenn der Befund das rechtfertigt.

## Kein Bug-Bounty-Programm

Derzeit gibt es kein bezahltes Bounty-Programm. Wir wollen nicht den Eindruck erwecken, dass eines existiert. Meldungen
sind dennoch erwünscht, werden von den Maintainern gelesen und gewürdigt.

---

## Unterstützte Versionen

| Release-Zweig | Status | Sicherheitsfixes |
|---------------|--------|------------------|
| 2.4.x | Aktuell | Ja |
| 2.3.x | Abgelöst | Nur kritische Fixes nach unserem Ermessen |
| 2.2.x und früher | Ende des Supports | Nein |

Aktualisieren Sie über den Plattform-Store. Eine Schlüssel-Verwahrungsänderung schreibt den Wrap-Datensatz neu, niemals die
Tresorinhalte — ein Upgrade verschlüsselt bestehende Einträge nicht neu und gefährdet sie nicht — siehe
[M2](milestones/m2-hardware-root-of-trust.md#36-upgradepfad).
