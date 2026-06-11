# Passwörter

Diese Kategorie vereint Passwort-Cracking, Wordlist-Management und das Aufspüren von
Klartext-Geheimnissen auf dem eigenen System.

## Passwörter (Cracking)

Vereintes Frontend für mehrere Cracker:
- **hashcat** — GPU-beschleunigtes Cracking
- **john** — John the Ripper
- **hydra** — Online-Brute-Force (SSH, FTP, HTTP …)
- **Hash-Identifikation** — erkennt den Hash-Typ automatisch
- **Credential-Store** — verwaltet gefundene Zugangsdaten
- **VirusTotal-Lookup** — Hash/URL/IP gegen VirusTotal prüfen (API-Key in den Einstellungen)

## Wordlists

Wordlist-Manager mit vier Bereichen:
- **Manager** — analysieren, deduplizieren, sortieren, nach Länge filtern
- **Kombinieren** — mehrere Listen zusammenführen
- **Regeln** — hashcat-Regeln/Mutationen anwenden (Preset-Auswahl)
- **Crunch** — Wortlisten generieren (Python-intern, kein externes Tool nötig)

## Secrets *(read-only)*

Sucht **Klartext-Geheimnisse** auf deinem eigenen System — genau die Stellen, die auch
Schadsoftware im Benutzerkontext auslesen könnte:

| Quelle | Was gefunden wird |
|--------|-------------------|
| WLAN-Profile | gespeicherte Klartext-Schlüssel (`netsh … key=clear`) |
| Credential Manager | gespeicherte Anmeldedaten (cmdkey) |
| PuTTY / WinSCP | Session-Hosts, gespeicherte (Proxy-)Passwörter |
| PowerShell-History | Zeilen mit Passwort-/Token-Mustern (im Klartext angezeigt) |
| .git-credentials | Klartext-Repo-Zugänge |
| SSH-Keys | private Schlüssel (Passphrase-Hinweis) |
| .rdp-Dateien | gespeicherte RDP-Passwörter |

Befunde werden mit konkreter Härtungs-Empfehlung angezeigt und lassen sich an das [[Reporting]]
übergeben. Es wird **nichts** verändert oder gelöscht.

---

Siehe auch: [[Angriffstests]] (Passwort-Audit) · [[Härtung]] (Konten)
