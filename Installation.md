# Installation

Die Suite läuft unter **Windows 10/11** mit **Python 3.12+**. Externe Sicherheitswerkzeuge (nmap,
hashcat, Wireshark …) werden — sofern installiert — automatisch erkannt; fehlende Tools lassen
sich nachrüsten, ohne dass die Suite ihren Dienst verweigert.

## Voraussetzungen

- **Windows 10 oder 11**
- **Python 3.12 oder neuer**
- Python-Pakete: `pillow`, `scapy`, `requests`, `pywin32` (für einzelne Module)
- Optional, aber empfohlen — externe Tools (siehe unten)

## Variante A — Installer (empfohlen)

Lade den **`G4MEOVER_Setup.exe`** aus den [Releases](../../releases) herunter. Der Installer
bringt die wichtigsten Werkzeuge bereits eingebettet mit (gobuster, feroxbuster, John the Ripper,
nikto, ExploitDB/searchsploit, Hydra, Masscan, WhatWeb) und lädt nmap, Wireshark und hashcat bei
Bedarf nach.

1. `G4MEOVER_Setup.exe` als **Administrator** ausführen
2. Installationspfad wählen (z. B. `C:\tools\G4MEOVER`)
3. Komponenten auswählen
4. Desktop-/Startmenü-Verknüpfung anlegen lassen

## Variante B — Standalone-EXE

`G4MEOVER_Suite.exe` aus den Releases starten — keine Python-Installation nötig. Externe Tools
müssen separat vorhanden sein, damit die jeweiligen Module sie nutzen können.

## Variante C — Aus dem Quellcode

```bash
git clone https://github.com/G4MEOVER18/g4meover-security-suite.git
cd g4meover-security-suite
pip install pillow scapy requests pywin32
python openclaw_suite.py
```

## Externe Werkzeuge

| Tool | Zweck | Modul |
|------|-------|-------|
| nmap | Port-Scanner | Netzwerk, Exposure |
| masscan | Schnell-Port-Scanner | Netzwerk |
| hashcat | GPU-Hash-Cracking | Passwörter, Wordlists, Passwort-Audit |
| john | Password Cracker | Passwörter |
| hydra | Online-Brute-Force | Passwörter |
| gobuster / feroxbuster | Directory-Brute-Force | Web-Testing |
| nikto | Web-Schwachstellen | Web-Testing |
| sqlmap | SQL-Injection | Web-Testing |
| tshark / Wireshark | Paket-Analyse | Live Capture |
| searchsploit | ExploitDB-Suche | Exploits |
| whatweb | Web-Fingerprinting | Web-Testing |
| impacket (secretsdump) | NTLM-Hash-Extraktion | Passwort-Audit |

> **Tool-Erkennung:** Die Suite sucht beim Start automatisch nach diesen Werkzeugen. In den
> [[Konfiguration|Einstellungen]] kannst du individuelle Pfade hinterlegen und die Erkennung
> erneut anstoßen. Der Tool-Zähler in der Statusleiste zeigt, wie viele erkannt wurden.

## Defender-Hinweis

Da die Suite echte Sicherheitswerkzeuge bündelt, kann Microsoft Defender einzelne Tools oder die
Setup-EXE als verdächtig einstufen. Für das eigene Testsystem liegt dem Installer ein Skript bei
(`installer/add_defender_exclusions.ps1`), das passende Ausnahmen setzt. Es erfordert
Administratorrechte; bei aktivem **Manipulationsschutz** muss dieser einmalig deaktiviert werden.
Siehe auch [[Sicherheitshinweise]].
