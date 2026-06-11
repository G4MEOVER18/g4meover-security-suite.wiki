# Architektur

Die Suite ist modular aufgebaut: Ein schlankes Hauptfenster lädt eigenständige Modul-Klassen in ein
verschachteltes Tab-System. Diese Seite richtet sich an alle, die die Suite verstehen oder
**eigene Module** ergänzen wollen.

## Überblick

```
openclaw_suite.py        Hauptfenster (Tk), Header, Notebook, Statusleiste
├── utils/
│   ├── theme.py         Catppuccin-Mocha-Farben, SEVERITY_COLORS, ttk-Styles
│   ├── tool_detector.py automatische Erkennung externer Werkzeuge
│   ├── icons.py         Tab-Icons (zur Laufzeit generiert)
│   └── oui_mini.py      OUI-/SSID-Datenbank
└── modules/
    ├── base.py          BaseModule — gemeinsame Basisklasse
    ├── dashboard.py, network.py, …  (je ein Modul pro Tab)
    └── reporting.py     Findings-Manager + Report-Generator
```

## Tab-Struktur

Statt vieler flacher Tabs gruppiert das Hauptfenster die Module in **10 Kategorien** mit
verschachtelten Notebooks (Dashboard · Recon · WLAN · Passwörter · Härtung · Angriffstests ·
Forensik · Reporting · Einstellungen · Hilfe). Eine interne Zuordnung merkt sich, in welcher Gruppe
ein Modul liegt, sodass die Quickstart-Buttons des Dashboards direkt zum richtigen Unter-Tab
springen können.

## BaseModule

Alle Module erben von `BaseModule` (`modules/base.py`) und nutzen dessen Helfer:

| Helfer | Zweck |
|--------|-------|
| `_build()` | wird im Konstruktor aufgerufen; hier baut das Modul seine UI |
| `_section()`, `_section_expand()` | gerahmte Bereiche |
| `_log_widget()`, `_log(widget, text, tag)` | farbcodiertes Output-Log |
| `_entry_row(parent, label, var, browse_fn=…)` | Eingabezeile mit optionalem Datei-Dialog |
| `_run_tool(cmd, …)` | externes Tool in einem Hintergrund-Thread starten |
| `_ps_json(ps_script, timeout)` | PowerShell ausführen und JSON parsen *(siehe unten)* |
| `_report_finding(title, severity, desc, evidence)` | Befund an das Reporting senden |

## Der `_ps_json`-Helfer

Die Defensive-Audits gewinnen ihre Daten über PowerShell. `_ps_json` führt ein PS-Skript aus und
parst dessen JSON-Ausgabe. Wichtig: Er erzwingt **UTF-8** sowohl bei der PowerShell-Ausgabe
(`[Console]::OutputEncoding`) als auch beim Dekodieren in Python — sonst sprengen Umlaute oder
beliebige Event-Log-Inhalte den Windows-Standard-Decoder (cp1252). Rückgabe ist stets
`(data, error)`.

## Reporting-Verdrahtung

Nach dem Instanziieren setzt das Hauptfenster den `_report_cb` aller Audit-Module auf
`reporting.add_finding`. Dadurch kann jedes Audit seine Befunde thread-sicher und mit
Duplikat-Schutz in den Bericht überführen.

## Eigenes Modul hinzufügen

1. Neue Klasse in `modules/mein_modul.py`, von `BaseModule` abgeleitet, `_build()` implementieren.
2. In `openclaw_suite.py` importieren, in der passenden Kategorie instanziieren und als Tab anlegen.
3. Für Audit-Module: `_report_cb` in der Verdrahtungs-Schleife ergänzen und einen „An Reporting"-Button anbieten.

> **Konvention:** Das Output-Log-Widget eines Moduls immer als `self._output` (o. ä.) speichern —
> **nicht** als `self._log`, da das der Name der Log-Methode ist.

---

Siehe auch: [[Konfiguration]] · [[Modul-Übersicht]]
