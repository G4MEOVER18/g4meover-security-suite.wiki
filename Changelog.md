# Changelog

---

## v1.5 (2026-06-03)

### Neue Module (Phase 5)

**Live Capture (Tab 10)**
- tshark-basierte Echtzeit-Paketerfassung
- Interface-Discovery via `tshark -D`
- BPF-Capture-Filter
- Protokoll-Farbcodierung: HTTP/DNS (grün), TLS/SSL (gelb), ICMP (orange), ARP (lila)
- PCAP speichern
- Display-Filter auf gespeicherte PCAP
- Paketzähler

**Wordlist-Manager (Tab 11)**
- 4 Sub-Tabs: Manager / Kombinieren / Regeln & Mutationen / Crunch
- Statistik-Analyse: Zeilen gesamt, eindeutig, Dateigröße, kürzeste/längste Einträge
- Deduplizierung, Sortierung, Längenfilter, Kleinschreibung
- Mehrere Wordlists kombinieren
- hashcat `--stdout` Regel-Anwendung mit Preset-Auswahl (best64, dive, T0XlC, d3ad0ne)
- Python-Crunch via `itertools.product` (kein externes Tool nötig)

**Network Isolation Tester (Tab 12)**
- Segment-Isolation-Test: TCP-Connect (Port 80/443/22) oder ICMP-Ping
- Schneller Port-Scan: 24 bekannte gefährliche Ports mit CVE-Referenzen
- nmap SYN-Scan-Option für genauere Ergebnisse
- CVE-Referenz-Tab: EternalBlue, BlueKeep, Log4Shell u.a.

**VirusTotal-Lookup (in Tab 6 Passwörter)**
- Hash / URL / IP-Abfrage gegen VirusTotal API v3
- AV-Erkennungen im Treeview (Engine → Ergebnis → Kategorie)
- Scan-Statistiken: Erkennungen / Gesamt / Scan-Datum / Dateiname / Größe
- API-Key-Feld mit Show/Hide-Toggle
- HTTP 404 → Klare "Unbekannte Datei"-Meldung

### Neue Datei

**`installer/add_defender_exclusions.ps1`**
- PowerShell-Script zum Einrichten von Windows Defender Ausnahmen
- Pfade, Prozesse, Dateiendungen für alle 13 Pentest-Tools
- Überspringt bereits vorhandene Ausnahmen
- Farbige Konsolenausgabe mit Zusammenfassung

### Geändert

- `openclaw_suite.py`: Version 1.4 → 1.5, 3 neue Tabs (gesamt: 15)
- `G4MEOVER_Suite.spec`: hiddenimports um live_capture, wordlist, isolation erweitert
- `version_info.txt`: 1.3.0.0 → 1.5.0.0

---

## v1.4 (2026-06-01)

### UI-Overhaul

- **Tab-Icons**: PIL-generierte Farbpunkte (Catppuccin Mocha Palette) für alle Tabs
- **Logo im Header**: G4MEOVER-Logo prominent in der Toolbar
- **Versionsbadge**: Direkt neben dem Logo sichtbar
- **About-Dialog**: Logo-zentriert, 2-spaltige Tool-Liste mit Status-Dots
- **Theme-Verbesserungen**: Hover-States, Teal/Warning-Buttons, Treeview-Headings

### Aktivitäts-Dot

- Statuszeile zeigt blinkenden Dot bei aktiver Tool-Ausführung
- Grün = erfolgreich beendet, Rot = Fehler

### Handshake-Sniffer Fix

- Interface-Erkennung nutzt tshark-Pfad aus Config (kein PATH-Problem mehr)
- Robusteres Interface-Parsing

### Installer (G4MEOVER_Setup.exe)

- gobuster, feroxbuster, John the Ripper, nikto, ExploitDB vollständig gebündelt
- Hydra, masscan, whatweb als Python-Wrapper eingebunden
- Größe: ~89 MB (alle Tools offline)

---

## v1.3 (2025)

### Neue Module

- **PMKID-Sniffer (Tab 5)**: PMKID-Capture ohne Client
- **OSINT & Recon**: crt.sh Subdomain-Enumeration ergänzt
- **Exploit Research**: NIST NVD CVE-API integriert

### Sonstiges

- Deutsches README
- Desktop-Shortcut-Installer
- g4meover.ico als App-Icon
- Erstes Release auf GitHub

---

## v1.2 (intern)

- Handshake-Sniffer (Tab 4) hinzugefügt
- Masscan in Netzwerk-Tab integriert
- Reporting: HTML-Export

---

## v1.1 (intern)

- Web-Testing Tab: feroxbuster + whatweb ergänzt
- Shodan-Integration in OSINT
- Proxy-Unterstützung für Web-Module

---

## v1.0 (intern) – "OpenClaw"

- Initiale Version unter dem Namen "OpenClaw"
- 9 Module: Dashboard, Netzwerk, WiFi/WPA, Passwörter, Web, OSINT, Exploit Research, Reporting, Einstellungen
- Catppuccin Mocha Dark Theme
- Python 3.12 / tkinter
