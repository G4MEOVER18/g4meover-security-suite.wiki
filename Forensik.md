# Forensik / Monitoring

Werkzeuge, um Spuren von Angriffen und unautorisierte Veränderungen auf dem eigenen System zu
erkennen. Beide Module sind **read-only**.

## Integrität

Zwei Werkzeuge in einem Modul:

**Persistence-Audit** — listet typische Autostart-/Persistenz-Orte und markiert unsignierte bzw.
Nicht-Microsoft-Einträge (genau dort nistet sich Schadsoftware ein):
- Registry Run-/RunOnce-Keys (HKLM + HKCU)
- Autostart-Ordner
- Auto-Start-Dienste
- geplante Tasks (Scheduled Tasks)

Jeder Eintrag wird mit Authenticode-Signatur angezeigt; verdächtige (unsignierte/unbekannte)
Einträge werden rot hervorgehoben und lassen sich an das [[Reporting]] übergeben.

**File-Integrity-Monitoring (FIM)** — legt eine **SHA256-Baseline** eines Verzeichnisses an
(gespeichert als JSON im Workspace) und meldet beim nächsten Lauf, welche Dateien **neu**,
**geändert** oder **gelöscht** wurden. Ideal, um kritische Verzeichnisse dauerhaft zu überwachen.

## Event-Logs

Liest sicherheitsrelevante Windows-Events und stellt sie übersichtlich dar:

| Event-ID | Bedeutung |
|----------|-----------|
| 4625 | fehlgeschlagene Anmeldungen (Brute-Force-Indikator) |
| 7045 | neu installierte Dienste |
| 4104 | verdächtige PowerShell-ScriptBlocks (IEX, DownloadString, -enc …) |
| 1116/1117/1015/1006 | Defender-Funde und -Aktionen |

Kategorie und Zeitfenster sind wählbar. Das Security-Log (4625) erfordert Administratorrechte.

---

Siehe auch: [[Härtung]] · [[Angriffstests]] · [[Reporting]]
