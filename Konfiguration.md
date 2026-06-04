# Konfiguration

Die Suite speichert alle Einstellungen in `suite_config.json` im Programmverzeichnis. Die Datei wird beim ersten Start automatisch erstellt und über den **Einstellungen-Tab** (Tab 14) verwaltet.

---

## suite_config.json

```json
{
  "tool_nmap":         "C:\\Program Files (x86)\\Nmap\\nmap.exe",
  "tool_hashcat":      "C:\\tools\\Pentesting\\hashcat-6.2.6 (1)\\hashcat-6.2.6\\hashcat.exe",
  "tool_gobuster":     "C:\\tools\\gobuster\\gobuster.exe",
  "tool_feroxbuster":  "C:\\tools\\feroxbuster\\feroxbuster.exe",
  "tool_nikto":        "C:\\tools\\nikto\\nikto.bat",
  "tool_sqlmap":       "C:\\Users\\...\\Scripts\\sqlmap.exe",
  "tool_hydra":        "C:\\tools\\hydra\\hydra.bat",
  "tool_john":         "C:\\tools\\john\\john-1.9.0-jumbo-1-win64\\run\\john.exe",
  "tool_masscan":      "C:\\tools\\masscan\\masscan.bat",
  "tool_tshark":       "C:\\Program Files\\Wireshark\\tshark.exe",
  "tool_msfconsole":   "C:\\metasploit-framework\\bin\\msfconsole.bat",
  "tool_searchsploit": "C:\\tools\\exploitdb\\searchsploit.bat",
  "tool_whatweb":      "C:\\tools\\whatweb\\whatweb.bat",
  "shodan_api_key":    "",
  "virustotal_api_key": "",
  "workspace":         "C:\\Users\\...\\pentest",
  "http_proxy":        ""
}
```

---

## Tool-Pfade

### Automatische Erkennung

Beim Start sucht `utils/tool_detector.py` in folgender Reihenfolge:

1. **`suite_config.json`** – Wert aus `tool_<name>` (höchste Priorität)
2. **Bekannte Pfade** – Vordefinierte Windows-Installationspfade
3. **`shutil.which()`** – System-PATH

### Manuelle Konfiguration

**Einstellungen-Tab → Tool-Pfade:**

Für jedes der 13 Tools gibt es ein Eingabefeld mit einem `…`-Button zum Durchsuchen. Nach dem Speichern (Button **Einstellungen speichern**) werden alle Tools beim nächsten Modul-Aufruf mit dem neuen Pfad verwendet.

### Erkannte Tool-Pfade (Defaults)

| Tool | Standard-Pfad |
|------|---------------|
| nmap | `C:\Program Files (x86)\Nmap\nmap.exe` |
| hashcat | `C:\tools\Pentesting\hashcat-6.2.6 (1)\hashcat-6.2.6\hashcat.exe` |
| gobuster | `C:\tools\gobuster\gobuster.exe` |
| feroxbuster | `C:\tools\feroxbuster\feroxbuster.exe` |
| nikto | `C:\tools\nikto\nikto.bat` |
| sqlmap | `%LOCALAPPDATA%\Programs\Python\Python312\Scripts\sqlmap.exe` |
| hydra | `C:\tools\hydra\hydra.bat` |
| john | `C:\tools\john\john-1.9.0-jumbo-1-win64\run\john.exe` |
| masscan | `C:\tools\masscan\masscan.bat` |
| tshark | `C:\Program Files\Wireshark\tshark.exe` |
| msfconsole | `C:\metasploit-framework\bin\msfconsole.bat` |
| searchsploit | `C:\tools\exploitdb\searchsploit.bat` |
| whatweb | `C:\tools\whatweb\whatweb.bat` |

---

## API-Keys

### Shodan

1. Kostenloses Konto auf [shodan.io](https://shodan.io) erstellen
2. Unter **My Account** den API-Key kopieren
3. In **Einstellungen → API-Keys → Shodan API-Key** eintragen

Freies Tier: max. 1 Abfrage/Sekunde, limitierte Filter

### VirusTotal

1. Konto auf [virustotal.com](https://www.virustotal.com) erstellen
2. Unter **My API key** den Key kopieren
3. In **Einstellungen → API-Keys → VirusTotal API-Key** eintragen

Freies Tier: 4 Anfragen/Minute, 500 Anfragen/Tag

---

## Workspace

Der Workspace ist ein Verzeichnis für alle Tool-Ausgaben:
- nmap XML/TXT-Exports
- Wordlisten
- PCAP-Dateien
- Screenshots

Standard: `C:\Users\<Name>\pentest`  
Änderbar unter **Einstellungen → Workspace**.

---

## HTTP-Proxy

Für Web-Module (nikto, sqlmap, Tech-Fingerprint) kann ein HTTP-Proxy konfiguriert werden:

```
http://127.0.0.1:8080
```

Kompatibel mit Burp Suite und mitmproxy.

---

## Einstellungen zurücksetzen

**Einstellungen-Tab → Zurücksetzen** löscht alle gespeicherten Pfade und startet die automatische Tool-Erkennung neu. Die `suite_config.json` wird auf Leer-Werte zurückgesetzt.
