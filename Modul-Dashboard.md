# Modul: Dashboard

**Tab 1**

---

## Übersicht

Das Dashboard ist die Startseite der Suite. Es zeigt den Status aller 13 Tools auf einen Blick, protokolliert alle Aktivitäten in einem Live-Log und bietet Quickstart-Buttons für häufige Workflows.

---

## Tool-Status-Grid

Zeigt alle 13 integrierten Tools als farbige Status-Kacheln:

```
┌─────────────────────────────────────────────────────┐
│  ✓ nmap          ✓ hashcat       ✓ gobuster         │
│  ✓ feroxbuster   ✓ nikto         ✓ sqlmap           │
│  ✓ hydra         ✓ john          ✓ masscan          │
│  ✓ tshark        ✓ msfconsole    ✓ searchsploit     │
│  ✓ whatweb                                          │
└─────────────────────────────────────────────────────┘
```

| Farbe | Bedeutung |
|-------|----------|
| Grün ✓ | Tool gefunden und ausführbar |
| Rot ✗ | Tool nicht gefunden |
| Grau — | Pfad nicht konfiguriert |

Klick auf eine Kachel öffnet den zugehörigen Tab.

---

## Activity-Log

Alle Tool-Ausführungen aus allen Modulen werden hier live protokolliert:

```
[08:30:15] NetworkModule: Nmap scan report for 192.168.1.1
[08:30:22] NetworkModule: 22/tcp open  ssh  OpenSSH 8.2
[08:31:00] WebModule: gobuster gestartet: http://192.168.1.50
[08:31:45] WebModule: /admin (Status: 200)
```

Format: `[HH:MM:SS] <ModulName>: <erste 80 Zeichen der Ausgabe>`

Der Log kann über **Log leeren** zurückgesetzt werden.

---

## Globales Ziel-Feld

Oben in der Toolbar befindet sich das globale Ziel-Feld. Alle Module lesen diesen Wert:

```
Ziel: 192.168.1.50
```

Wird das Ziel geändert, aktualisieren sich alle Tab-Zielfelder automatisch (via `tk.StringVar`-Tracing).

---

## Quickstart-Buttons

Vorkonfigurierte Scan-Workflows mit einem Klick:

| Button | Aktion |
|--------|--------|
| **Netzwerk-Quick-Scan** | nmap `-T4 -F` auf das globale Ziel |
| **Host-Discovery** | nmap `-sn -T4` auf das Subnetz |
| **Web-Check** | nikto + gobuster auf `http://<Ziel>` |
| **Vuln-Scan** | nmap `--script vuln` auf das Ziel |

---

## Aktivitäts-Dot

In der Statuszeile blinkt ein farbiger Punkt bei jeder aktiven Tool-Ausführung:

- **Blinkend blau** – Tool läuft
- **Statisch grün** – Zuletzt erfolgreich
- **Statisch rot** – Zuletzt mit Fehler beendet

---

## About-Dialog

Klick auf das G4MEOVER-Logo im Header öffnet den About-Dialog:
- Version-Nummer
- Autor
- Tool-Liste mit Status-Dots
- GitHub-Link
