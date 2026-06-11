# Angriffstests

Diese Kategorie prüft die Widerstandsfähigkeit deines **eigenen** Systems unter realistischeren
Bedingungen. Sie kombiniert read-only Audits mit klar gekennzeichneten, **reversiblen** Tests, die
ihre Aktionen sofort wieder aufräumen.

> ⚠️ Ausschließlich für das eigene System gedacht (Selbst-Assessment, EDR-/Defender-Validierung).

## Privesc — Privilege-Escalation-Audit *(read-only)*

Sucht klassische lokale Privilege-Escalation-Vektoren (im Stil von PowerUp/winPEAS):

- **Unquoted Service Paths** mit beschreibbarem Verzeichnis
- **beschreibbare Dienst-Binaries/-Verzeichnisse** (durch Standardnutzer)
- **AlwaysInstallElevated** (MSI als SYSTEM)
- **beschreibbare PATH-Verzeichnisse** (DLL-/Binary-Planting)
- **Autologon-Klartext-Passwort** in der Registry
- **gespeicherte Credentials** (cmdkey)
- **Unattend/Sysprep-Dateien** mit Passwörtern
- **UAC-Verhalten** für Administratoren

**Aktive Verifikation:** Auf Wunsch prüft die Suite per echtem Schreibtest (Datei anlegen + sofort
löschen), ob ein gefundenes Verzeichnis *tatsächlich* beschreibbar — also ausnutzbar — ist, und
markiert bestätigte Vektoren.

## Exposure — Lokale Angriffsfläche *(read-only)*

Zeigt, welche Dienste auf deinem System lauschen: pro Listener das **Programm**, ob es **signiert**
ist, und ob er nur **lokal** (127.0.0.1) oder **nach außen** erreichbar ist. Unsignierte und
extern erreichbare Listener werden hervorgehoben. Ein optionaler **nmap-Self-Scan** gegen die
eigene IP zeigt die Außensicht.

## Vuln-Scan
Eigene Seite: [[Vuln-Scan]].

## AV / EDR-Funktionstest

Prüft, ob deine Verteidigung greift — mit **harmlosen** Mitteln:

- **EICAR-Test**: legt die offizielle EICAR-Antivirus-Testdatei (kein Schadcode) im Temp-Ordner ab
  und beobachtet, ob Defender sie sofort erkennt/entfernt. Die Datei wird in jedem Fall wieder
  aufgeräumt; zusätzlich wird das Defender-Event-Log auf den Fund geprüft.
- **Schutzschichten & ASR**: Übersicht aller aktiven Defender-Schutzfunktionen und
  Attack-Surface-Reduction-Regeln (Block-/Audit-Modus).

## EDR-Detection-Tests *(reversibel)*

Führt harmlose, **sofort rückgängig gemachte** Simulationen bekannter Angriffstechniken (MITRE
ATT&CK) aus und prüft, ob deine Verteidigung sie erkennt oder durchlässt:

| Technik | Test |
|---------|------|
| T1059 | AMSI-Funktionstest (Script-Scanning) |
| T1547.001 | Run-Key-Persistence anlegen + sofort löschen |
| T1053.005 | Scheduled-Task-Persistence anlegen + sofort löschen |
| T1003.001 | LSASS-Handle mit minimalen Rechten öffnen/schließen |
| T1059.001 | verdächtiger Prozess-Spawn |

Das Ergebnis zeigt je Test **„erkannt/blockiert"** oder **„durchgelassen"** — durchgelassene Tests
deuten auf fehlende ASR-Regeln oder Schutzfunktionen hin.

## Passwort-Audit *(lokal, Adminrechte)*

Lokaler Stärke-Test der eigenen Konto-Passwörter: extrahiert die NTLM-Hashes der lokalen Konten
(`reg save` der SAM/SYSTEM-Hives + impacket `secretsdump`) und testet sie mit **hashcat** gegen
eine Wordlist. Geknackte (also schwache) Konto-Passwörter werden angezeigt; die Hive-Sicherungen
werden anschließend gelöscht.

---

Siehe auch: [[Härtung]] · [[Vuln-Scan]] · [[Forensik]]
