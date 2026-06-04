# Windows Defender Ausnahmen

Windows Defender erkennt viele legitime Pentesting-Tools als Malware und löscht oder blockiert sie. Das mitgelieferte PowerShell-Script richtet alle nötigen Ausnahmen ein.

---

## Script ausführen

```powershell
# PowerShell als Administrator öffnen, dann:
cd C:\Pfad\zu\g4meover-security-suite\installer
.\add_defender_exclusions.ps1
```

Oder per Rechtsklick auf die .ps1-Datei → **Als Administrator ausführen**.

---

## Was wird ausgeschlossen?

### Pfad-Ausnahmen

| Pfad | Tools |
|------|-------|
| `C:\tools` | Alle Pentest-Tools |
| `C:\metasploit-framework` | Metasploit |
| `C:\tools\exploitdb` | ExploitDB / searchsploit |
| `C:\tools\Pentesting\hashcat-6.2.6 (1)` | hashcat |
| `C:\tools\gobuster` | gobuster |
| `C:\tools\feroxbuster` | feroxbuster |
| `C:\tools\hydra` | Hydra |
| `C:\tools\john` | John the Ripper |
| `C:\tools\masscan` | Masscan |
| `C:\tools\nikto` | nikto |
| `C:\tools\whatweb` | WhatWeb |
| `C:\Data\KI\apps\openclaw` | G4MEOVER Suite |
| `%LOCALAPPDATA%\Programs\Python\Python312\Scripts` | sqlmap, pip-Tools |
| `C:\Program Files (x86)\Nmap` | nmap |
| `C:\Program Files\Wireshark` | Wireshark / tshark |
| `C:\wordlists` | Wordlisten |

### Prozess-Ausnahmen

`hashcat.exe`, `gobuster.exe`, `feroxbuster.exe`, `masscan.exe`, `nmap.exe`, `tshark.exe`, `dumpcap.exe`, `john.exe`, `ruby.exe` (nikto/whatweb), `perl.exe` (nikto), `msfconsole.bat`

### Dateiendungs-Ausnahmen

`.cap`, `.pcap`, `.pcapng`, `.hc22000`, `.hccapx`, `.hash`, `.potfile`, `.rule`, `.dict`, `.wordlist`

---

## Manuelle Ausnahme hinzufügen

```powershell
# Einzelnen Pfad ausschließen:
Add-MpPreference -ExclusionPath "C:\mein\tool"

# Einzelnen Prozess ausschließen:
Add-MpPreference -ExclusionProcess "mein_tool.exe"

# Dateiendung ausschließen:
Add-MpPreference -ExclusionExtension ".myext"
```

---

## Aktuelle Ausnahmen anzeigen

```powershell
$pref = Get-MpPreference
$pref.ExclusionPath
$pref.ExclusionProcess
$pref.ExclusionExtension
```

---

## Ausnahme entfernen

```powershell
Remove-MpPreference -ExclusionPath "C:\pfad\entfernen"
```

---

## Hinweise

- Das Script erkennt bereits vorhandene Ausnahmen und überspringt sie
- Nach Änderungen: Windows Defender Dienst neu starten oder rebooten
- **Real-Time Protection** muss eingeschaltet bleiben – nur gezielt ausschließen, nicht ganz deaktivieren
- Bei besonders aggressiven Erkennungen: Tool kurz mit deaktiviertem Defender entpacken, dann Ausnahme hinzufügen und Real-Time Protection wieder aktivieren

---

## Häufig von Defender blockierte Tools

| Tool | Erkannt als |
|------|------------|
| hashcat | `HackTool:Win32/Hashcat` |
| masscan | `Tool:Win32/Masscan` |
| mimikatz | `HackTool:Win32/Mikatz` |
| msfvenom-Payloads | `Trojan:Win32/Meterpreter` |
| Hydra | `HackTool:Win32/Hydra` |
| sqlmap | `Tool:Python/SQLMap` |
