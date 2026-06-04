# FAQ – Häufige Fragen & Problemlösungen

---

## Installation & Start

### Die Suite startet nicht / Python nicht gefunden

```
python: command not found
```

**Lösung:** Python 3.10+ installieren von [python.org](https://www.python.org/downloads/). Beim Installer-Assistenten **"Add Python to PATH"** aktivieren. Danach Terminal neu starten.

---

### Fehler: `ModuleNotFoundError: No module named 'PIL'`

```batch
pip install pillow
```

---

### Fehler: `ModuleNotFoundError: No module named 'scapy'`

```batch
pip install scapy
```

---

### Das Fenster öffnet sich, aber Tabs laden nicht

Meist fehlt eine Python-Abhängigkeit. Terminal öffnen und direkt starten:

```batch
python openclaw_suite.py
```

Die Fehlermeldung zeigt welches Modul fehlt.

---

### Auf Windows 11: Das Fenster sieht falsch aus (zu groß/zu klein)

Rechtsklick auf `openclaw_suite.py` → Eigenschaften → Kompatibilität → **"Hohe DPI-Einstellungen ändern"** → **"Von Anwendung"** setzen.

---

## Tools & Erkennung

### Meine Tools werden nicht erkannt (rote X im Dashboard)

1. **Einstellungen-Tab** öffnen
2. Pfad manuell mit `…`-Button eintragen
3. **Einstellungen speichern**
4. Suite neu starten

Alternativ: **"Tools automatisch erkennen"**-Button im Einstellungen-Tab.

---

### Windows Defender löscht meine Tools

Defender-Ausnahmen einrichten – siehe [[Defender-Ausnahmen]].

Kurzfassung:
```powershell
# Als Administrator:
.\installer\add_defender_exclusions.ps1
```

---

### nmap funktioniert, aber Stealth-Scan (`-sS`) schlägt fehl

SYN-Scans benötigen Raw-Socket-Zugriff → Suite als **Administrator** starten.

---

### tshark findet keine Interfaces

- Npcap prüfen: Ist Npcap (nicht WinPcap!) installiert?
- Npcap-Installer mit **"WinPcap API-compatible Mode"** neu installieren
- Suite als Administrator starten

---

### hashcat: `No devices found/left`

- OpenCL-Treiber für GPU installieren (AMD ROCm / NVIDIA CUDA)
- Für CPU-only: `--opencl-device-types 1` hinzufügen (Custom-Modus im Tab)
- Virtualisierte Umgebungen (VMs) haben oft keinen GPU-Zugriff

---

### sqlmap findet keine Injection

- Level erhöhen: `--level=3`
- Risk erhöhen: `--risk=2`
- Manuell prüfen ob der Parameter wirklich in SQL landet
- Cookie/Session hinzufügen wenn Login nötig

---

## Live Capture

### Interface-Dropdown ist leer

- tshark-Pfad in Einstellungen prüfen
- Als Administrator starten (Npcap benötigt Admin für manche Interfaces)
- `tshark -D` manuell im Terminal ausführen und Ausgabe prüfen

---

### Capture startet, aber keine Pakete erscheinen

- Richtiges Interface gewählt? (Ethernet vs. WiFi)
- BPF-Filter zu restriktiv? Filter leer lassen zum Testen
- Firewall des Hosts blockiert eingehende Pakete?

---

## VirusTotal

### `HTTP 401 – Unauthorized`

API-Key fehlt oder falsch. In **Einstellungen → VirusTotal API-Key** eintragen.

### `HTTP 404 – Hash nicht gefunden`

Die Datei ist VirusTotal unbekannt – noch nie hochgeladen worden. Das ist kein Fehler, sondern eine valide Antwort.

### Rate-Limit überschritten (429)

Free-Tier: 4 Anfragen/Minute, 500/Tag. Warten oder Premium-API-Key nutzen.

---

## Shodan

### Keine Ergebnisse bei IP-Suche

- Shodan indexiert nicht jede IP. Unbekannte IPs → kein Eintrag.
- Free-Plan: Einige Felder sind eingeschränkt.
- API-Key prüfen: **Einstellungen → Shodan API-Key**

---

## Reporting

### Export schlägt fehl

- Workspace-Verzeichnis existiert? → **Einstellungen → Workspace** prüfen
- Schreibrechte im Zielverzeichnis?
- Ausgabepfad hat Sonderzeichen? → Einfachen Pfad ohne Umlaute wählen

---

## EXE-Build

### PyInstaller findet Module nicht

In `G4MEOVER_Suite.spec` → `hiddenimports` fehlende Module ergänzen:

```python
hiddenimports=[
    ...
    'modules.mein_neues_modul',
    ...
]
```

### Die EXE startet, aber Tabs laden nicht

Fehlende `datas` in der `.spec`-Datei. Alle Unterverzeichnisse müssen eingetragen sein:

```python
datas=[
    ('modules', 'modules'),
    ('utils',   'utils'),
    ('assets',  'assets'),
    ('suite_config.json', '.'),
]
```

---

## Bekannte Einschränkungen

| Einschränkung | Beschreibung |
|--------------|-------------|
| Kein WPA3 | hashcat unterstützt WPA3/SAE nicht |
| Kein Monitor-Mode | Windows macht Monitor-Mode schwierig; USB-Adapter empfohlen |
| Kein IPv6-Scan | nmap IPv6 (`-6`) ist nicht direkt im UI konfigurierbar; Custom-Modus nutzen |
| Kein Live-Deauth | Deauthentication-Frames werden nicht gesendet; externe Tools nötig |
| Metasploit-Integration | Nur Launcher, keine interaktive MSF-Sitzung in der GUI |
