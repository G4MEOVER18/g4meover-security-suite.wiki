# Architektur & Entwickler-Guide

---

## Übersicht

G4MEOVER ist nach einem einfachen, flachen Modul-Pattern aufgebaut. Alle 15 Tabs erben von einer gemeinsamen Basisklasse und folgen denselben Konventionen.

---

## Verzeichnisstruktur

```
pentest-suite/
├── openclaw_suite.py       ← Einstiegspunkt, Hauptfenster, Notebook
├── suite_config.json       ← Persistente Konfiguration
├── modules/
│   ├── base.py             ← BaseModule (Basisklasse)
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
└── utils/
    ├── theme.py            ← Catppuccin Mocha Farben + ttk-Style
    ├── tool_detector.py    ← Automatische Tool-Erkennung
    ├── icons.py            ← PIL-generierte Tab-Icons
    └── oui_mini.py         ← OUI/BSSID-Datenbank
```

---

## BaseModule

Alle Module erben von `BaseModule(ttk.Frame)`:

```python
from modules.base import BaseModule

class MeinModul(BaseModule):
    def _build(self):
        # UI hier aufbauen
        self._info_bar(self, "Kurzbeschreibung des Moduls")
        section = self._section(self, "Mein Abschnitt")
        self._target_var  # globaler Ziel-String
        self._tools       # {'nmap': 'C:\\...\\nmap.exe', ...}
        self._output = self._log_widget(self)
```

### Konstruktor-Signatur

```python
BaseModule(parent, cfg: dict, target_var: tk.StringVar,
           activity_cb=None, tools: dict | None = None)
```

| Parameter | Typ | Beschreibung |
|-----------|-----|-------------|
| `parent` | `tk.Widget` | Übergeordnetes Widget (Notebook-Tab) |
| `cfg` | `dict` | Geladene `suite_config.json` |
| `target_var` | `tk.StringVar` | Globaler Ziel-Context (geteilt) |
| `activity_cb` | `callable` | Callback → Dashboard-Activity-Log |
| `tools` | `dict` | Tool-Pfade aus `detect_all()` |

---

## Kritische API-Konventionen

### `_log(widget, text, tag)`

**widget ist immer das ERSTE Argument!**

```python
# Korrekt:
self._log(self._output, "Text\n", "green")

# Falsch (vertauscht):
self._log("Text", self._output, "green")  # → TypeError
```

### Thread-sicheres Logging

Alle `_log`-Aufrufe aus Threads müssen über `self.after(0, ...)`:

```python
def _mein_thread(self):
    # In Background-Thread:
    self.after(0, self._log, self._output, "Ergebnis\n", "cyan")
```

### Log-Widget benennen

```python
# Korrekt: self._output oder self._xxx_log
self._output = self._log_widget(self)

# FALSCH: self._log ist bereits die Methode!
self._log = self._log_widget(self)  # → überschreibt die Methode!
```

---

## Tool-Runner

Für externe Tool-Ausführung:

```python
self._run_tool(
    cmd=["nmap", "-sn", self._target_var.get()],
    cwd=None,
    log_widget=self._output,
    on_line=self._on_nmap_line,   # optional: pro Zeile callback
    on_done=self._on_done,        # optional: am Ende callback
    start_btn=self._btn_start,    # optional: wird disabled
    stop_btn=self._btn_stop,      # optional: wird enabled
)
```

Intern startet `_run_tool` einen Daemon-Thread. Der Prozess kann mit `_stop_tool()` beendet werden.

### Auto-Tag-Farben

`_auto_tag(line)` ordnet Zeilen automatisch Farben zu:

| Schlüsselwort | Farbe |
|--------------|-------|
| error, failed, fatal, no such | rot |
| warning, warn | gelb |
| open, found, success, cracked, + | grün |
| filtered, closed | orange |

---

## UI-Helper

### `_section(parent, title)` → LabelFrame
```python
fs = self._section(self, "Scan-Optionen")
```

### `_section_expand(parent, title)` → LabelFrame (fill=both)
```python
fl = self._section_expand(self, "Output")  # für Log-Widgets
```

### `_entry_row(parent, label, var, browse_fn=None)`
```python
self._entry_row(section, "Ziel:", self._target_var)
self._entry_row(section, "Datei:", self._file_var,
                browse_fn=lambda: self._browse_file(self._file_var, "PCAP wählen"))
```

### `_info_bar(parent, text)`
```python
self._info_bar(self, "nmap – Netzwerk-Scanner. Entdeckt Hosts und Ports.")
```

### `_tooltip(widget, text)`
```python
btn = ttk.Button(...)
self._tooltip(btn, "Startet den Scan mit den gewählten Optionen")
```

---

## Neues Modul hinzufügen

### 1. Modul-Datei erstellen

```python
# modules/mein_modul.py
from modules.base import BaseModule
import tkinter as tk
from tkinter import ttk

class MeinModul(BaseModule):
    def _build(self):
        self._info_bar(self, "Beschreibung meines Moduls.")
        
        s = self._section(self, "Einstellungen")
        self._ziel_var = tk.StringVar()
        self._entry_row(s, "Ziel:", self._ziel_var)
        
        ttk.Button(s, text="Starten",
                   command=self._starten).pack(pady=4)
        
        self._output = self._log_widget(self)
    
    def _starten(self):
        import threading
        threading.Thread(target=self._thread, daemon=True).start()
    
    def _thread(self):
        self.after(0, self._log, self._output, "Starte...\n", "cyan")
        # Tool ausführen...
        self.after(0, self._log, self._output, "Fertig!\n", "green")
```

### 2. In openclaw_suite.py einbinden

```python
# Import hinzufügen:
from modules.mein_modul import MeinModul

# In _build_notebook():
self._mein = MeinModul(nb, self._cfg, self._target_var,
                       self._activity_log, self._tools)

# In tab_defs:
(self._mein, "network", "  Mein Modul  "),
```

### 3. In G4MEOVER_Suite.spec einbinden

```python
hiddenimports=[
    ...
    'modules.mein_modul',
    ...
]
```

---

## Theme-System

Alle Farben aus `utils/theme.py`:

```python
from utils.theme import DARK, SEVERITY_COLORS, CVSS_COLOR

DARK = {
    "bg":      "#1e1e2e",   # Haupthintergrund
    "fg":      "#cdd6f4",   # Text
    "entry":   "#313244",   # Eingabefelder
    "accent":  "#89b4fa",   # Akzentfarbe (Blau)
    "green":   "#a6e3a1",
    "red":     "#f38ba8",
    "yellow":  "#f9e2af",
    "orange":  "#fab387",
    "purple":  "#cba6f7",
    "teal":    "#94e2d5",
    "panel":   "#181825",   # Tab-Bar, Panel-Hintergrund
    "border":  "#45475a",   # Rahmen, Trennlinien
    "btn":     "#313244",   # Button-Hintergrund
    "btn_act": "#45475a",   # Button-Hover
}
```

**Button-Styles:**

| Style | Farbe | Verwendung |
|-------|-------|-----------|
| `TButton` | Standard grau | Standard |
| `Accent.TButton` | Blau, fett | Primäre Aktionen |
| `Danger.TButton` | Rot, fett | Stopp, Löschen |
| `Success.TButton` | Grün, fett | Bestätigen, Speichern |
| `Teal.TButton` | Teal | Sekundäre Aktionen |
| `Warning.TButton` | Gelb | Achtung-Aktionen |

---

## Tool-Erkennung

```python
from utils.tool_detector import detect_all

# Im Hauptfenster:
tools = detect_all(cfg)  # cfg = suite_config.json als dict

# Lookup im Modul:
nmap_path = self._tools.get("nmap", "")
if not nmap_path:
    self._log(self._output, "[!] nmap nicht gefunden\n", "red")
    return

# Oder mit Fehler-Handling:
nmap = self._require_tool("nmap", self._output)
if not nmap:
    return  # Fehler bereits geloggt
```

---

## Konfiguration lesen/schreiben

```python
# Lesen (im Konstruktor verfügbar als self.cfg):
api_key = self.cfg.get("virustotal_api_key", "")
workspace = self.cfg.get("workspace", "C:\\pentest")

# Schreiben (Settings-Modul):
self.cfg["mein_setting"] = "wert"
_save_config(self.cfg)  # in openclaw_suite.py
```
