# Installation

## Methode 1: Installer (Empfohlen)

Der `G4MEOVER_Setup.exe` enthält die Suite **und alle Built-in-Tools** in einer einzigen EXE – kein Python, kein Internet-Download nötig.

1. **[Neueste Version herunterladen](https://github.com/G4MEOVER18/g4meover-security-suite/releases/latest)**
2. `G4MEOVER_Setup.exe` als **Administrator** ausführen
3. Installationspfad wählen (Standard: `C:\G4MEOVER`)
4. Der Installer entpackt alle Tools und erstellt einen Desktop-Shortcut
5. Suite über den Shortcut oder `G4MEOVER_Suite.exe` starten

**Enthaltene Built-in-Tools:** gobuster, feroxbuster, John the Ripper, nikto, ExploitDB/searchsploit, hydra, masscan, whatweb

---

## Methode 2: Portable EXE

`G4MEOVER_Suite.exe` ist eine portable EXE ohne Installer-Schritt – setzt jedoch voraus, dass Python und externe Tools bereits installiert sind.

1. `G4MEOVER_Suite.exe` aus dem [Release](https://github.com/G4MEOVER18/g4meover-security-suite/releases/latest) herunterladen
2. Direkt ausführen (kein Admin nötig, außer für manche Tools)
3. Beim ersten Start: **Einstellungen → Tool-Pfade** konfigurieren

---

## Methode 3: Source-Code (für Entwickler)

### Voraussetzungen

- Python 3.10 oder neuer (empfohlen: [Python 3.12](https://www.python.org/downloads/))
- pip (im Python-Installer enthalten)
- Git

### Schritt 1: Repository klonen

```batch
git clone https://github.com/G4MEOVER18/g4meover-security-suite.git
cd g4meover-security-suite
```

### Schritt 2: Python-Abhängigkeiten

```batch
pip install pillow scapy requests
```

| Paket | Zweck |
|-------|-------|
| `pillow` | Tab-Icons generieren, Screenshots |
| `scapy` | PCAP-Analyse, Paket-Inspektion |
| `requests` | VirusTotal API, OSINT-Abfragen |

### Schritt 3: Externe Tools installieren

Mindestens diese Tools für den vollen Funktionsumfang:

| Tool | Download | Installationspfad |
|------|----------|-------------------|
| **nmap** | [nmap.org](https://nmap.org/download.html) | `C:\Program Files (x86)\Nmap\` |
| **Wireshark/tshark** | [wireshark.org](https://www.wireshark.org/download.html) | `C:\Program Files\Wireshark\` |
| **hashcat** | [hashcat.net](https://hashcat.net/hashcat/) | `C:\tools\Pentesting\hashcat-6.2.6\` |
| **gobuster** | [GitHub](https://github.com/OJ/gobuster/releases) | `C:\tools\gobuster\` |
| **feroxbuster** | [GitHub](https://github.com/epi052/feroxbuster/releases) | `C:\tools\feroxbuster\` |
| **nikto** | [GitHub](https://github.com/sullo/nikto) | `C:\tools\nikto\` |
| **sqlmap** | `pip install sqlmap` | automatisch erkannt |
| **hydra** | [GitHub](https://github.com/vanhauser-thc/thc-hydra) | `C:\tools\hydra\` |
| **john** | [openwall.com](https://www.openwall.com/john/) | `C:\tools\john\` |
| **masscan** | [GitHub](https://github.com/robertdavidgraham/masscan) | `C:\tools\masscan\` |
| **Metasploit** | [metasploit.com](https://www.metasploit.com/download) | `C:\metasploit-framework\` |
| **ExploitDB** | [GitHub](https://github.com/offensive-security/exploitdb) | `C:\tools\exploitdb\` |
| **whatweb** | [GitHub](https://github.com/urbanadventurer/WhatWeb) | `C:\tools\whatweb\` |

### Schritt 4: Suite starten

```batch
python openclaw_suite.py
```

---

## Windows Defender Ausnahmen

Windows Defender blockiert viele Pentesting-Tools. Das mitgelieferte Script richtet alle nötigen Ausnahmen ein:

```powershell
# Als Administrator ausführen:
.\installer\add_defender_exclusions.ps1
```

Mehr dazu: [[Defender-Ausnahmen]]

---

## Desktop-Shortcut manuell erstellen

```powershell
$ws = New-Object -ComObject WScript.Shell
$sc = $ws.CreateShortcut("$env:USERPROFILE\Desktop\G4MEOVER Security Suite.lnk")
$sc.TargetPath = "python"
$sc.Arguments = "C:\Pfad\zu\openclaw_suite.py"
$sc.WorkingDirectory = "C:\Pfad\zu\"
$sc.Save()
```

---

## Verzeichnisstruktur nach Installation

```
g4meover-security-suite\
├── openclaw_suite.py          ← Einstiegspunkt
├── suite_config.json          ← Konfiguration (auto-generiert)
├── modules\                   ← 15 Tab-Module
│   ├── base.py                ← BaseModule-Basisklasse
│   ├── dashboard.py
│   ├── network.py
│   ├── wifi_wpa.py
│   ├── handshake.py
│   ├── pmkid.py
│   ├── passwords.py
│   ├── web.py
│   ├── osint.py
│   ├── exploit_research.py
│   ├── live_capture.py
│   ├── wordlist.py
│   ├── isolation.py
│   ├── reporting.py
│   ├── settings.py
│   └── help.py
├── utils\                     ← Shared Utilities
│   ├── theme.py               ← Catppuccin Mocha Farben
│   ├── tool_detector.py       ← Tool-Erkennung
│   ├── icons.py               ← PIL-generierte Tab-Icons
│   └── oui_mini.py            ← OUI/BSSID-Datenbank
├── assets\                    ← Icons, Logo
├── installer\                 ← Installer-Scripts
│   ├── g4meover_setup.py
│   ├── add_defender_exclusions.ps1
│   └── G4MEOVER_Setup.spec
└── dist\                      ← Gebaute EXEs (lokal)
```
