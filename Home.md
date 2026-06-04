# G4MEOVER Security Suite – Wiki

> **All-in-One Pentesting GUI für Windows** · Python 3.12 · tkinter · Catppuccin Mocha Dark

---

## Was ist G4MEOVER?

G4MEOVER ist eine vollständige Pentesting-Workbench für Windows, die 13 Security-Tools in einer einheitlichen, dunklen GUI vereint. Alle Module laufen in einem einzigen Fenster mit 15 Tabs – von der Netzwerk-Aufklärung über WiFi-Cracking bis hin zu Reporting.

```
G4MEOVER Security Suite  v1.5
├── 15 integrierte Module
├── 13 externe Tools (nmap, hashcat, tshark, ...)
├── Catppuccin Mocha Dark Theme
└── Python 3.12 / tkinter (kein Browser nötig)
```

---

## Schnellstart

```batch
REM 1. Repository klonen
git clone https://github.com/G4MEOVER18/g4meover-security-suite.git
cd g4meover-security-suite

REM 2. Abhängigkeiten installieren
pip install pillow scapy requests

REM 3. Starten
python openclaw_suite.py
```

Oder: **[G4MEOVER_Setup.exe](https://github.com/G4MEOVER18/g4meover-security-suite/releases/latest)** herunterladen – enthält alle Tools, kein Setup nötig.

---

## Die 15 Module

| # | Tab | Funktion | Tools |
|---|-----|----------|-------|
| 1 | **Dashboard** | Status-Grid, Activity-Log, Quickstart | — |
| 2 | **Netzwerk** | Host/Port-Discovery, Service-Erkennung | nmap, masscan |
| 3 | **WiFi / WPA** | PCAP→hc22000, WPA-Cracking | hashcat, tshark |
| 4 | **Handshake** | Handshake-Sniffer & Analyse | tshark |
| 5 | **PMKID** | PMKID-Capture | tshark |
| 6 | **Passwörter** | Hash-Cracking, Brute-Force, VirusTotal | hashcat, john, hydra |
| 7 | **Web-Testing** | Directory-Scan, Vuln-Scan, SQL-Injection | gobuster, feroxbuster, nikto, sqlmap |
| 8 | **OSINT & Recon** | WhoIs, DNS, Shodan, Geo, Subdomains | — |
| 9 | **Exploit Research** | CVE-Suche, Exploit-DB, MSF-Launcher | searchsploit, msfconsole |
| 10 | **Live Capture** | Echtzeit-Paketerfassung mit Farbcodierung | tshark |
| 11 | **Wordlist-Manager** | Analyse, Deduplizieren, Kombinieren, Crunch | hashcat |
| 12 | **Isolation Tester** | Netzwerksegmentierung prüfen, CVE-Ports | nmap |
| 13 | **Reporting** | Findings dokumentieren, HTML/MD-Export | — |
| 14 | **Einstellungen** | Tool-Pfade, API-Keys, Workspace, Proxy | — |
| 15 | **Hilfe** | Pentest-Workflow-Guide, Modul-Anleitungen | — |

---

## Wiki-Seiten

- [[Installation]] – Installer, Portable EXE, Source-Code
- [[Konfiguration]] – Tool-Pfade, API-Keys, suite_config.json
- [[Modul-Dashboard]] – Dashboard & Activity-Log
- [[Modul-Netzwerk]] – nmap & Masscan
- [[Modul-WiFi-WPA]] – WiFi/WPA-Cracking
- [[Modul-Handshake]] – Handshake-Sniffer
- [[Modul-PMKID]] – PMKID-Capture
- [[Modul-Passwörter]] – Cracking & VirusTotal
- [[Modul-Web-Testing]] – Directory-Scan & Vuln-Scan
- [[Modul-OSINT]] – Recon & Intelligence
- [[Modul-Exploit-Research]] – CVE & Exploits
- [[Modul-Live-Capture]] – tshark Live-Erfassung
- [[Modul-Wordlist-Manager]] – Wordlist-Verwaltung
- [[Modul-Isolation-Tester]] – Netzwerk-Isolation
- [[Modul-Reporting]] – Pentest-Berichte
- [[Architektur]] – Code-Struktur für Entwickler
- [[Defender-Ausnahmen]] – Windows Defender konfigurieren
- [[Pentest-Workflow]] – Typischer Ablauf eines Tests
- [[Changelog]] – Versionshistorie
- [[FAQ]] – Häufige Fragen & Problemlösungen

---

## Systemvoraussetzungen

| Anforderung | Minimum |
|-------------|---------|
| Betriebssystem | Windows 10 / 11 (64-bit) |
| Python | 3.10+ (empfohlen: 3.12) |
| RAM | 512 MB |
| Festplatte | 500 MB (ohne externe Tools) |

---

## Disclaimer

> Nur für **autorisierte Sicherheitstests**, CTF-Challenges und Bildungszwecke.  
> Die Verwendung gegen Systeme ohne ausdrückliche Genehmigung ist illegal.
