# G4MEOVER Security Suite

**All-in-One Security Suite für Windows — offensiv *und* defensiv.**
Python · tkinter · Catppuccin-Mocha-Design · 27 Module in 10 Kategorien.

> ⚠️ **Nur für autorisierte Sicherheitstests am eigenen System, CTF-Challenges und Bildung.**
> Setze die Werkzeuge ausschließlich gegen Systeme ein, für die du eine ausdrückliche Erlaubnis hast.

---

## Was ist die G4MEOVER Security Suite?

Die G4MEOVER Security Suite vereint ein komplettes Arsenal an Sicherheitswerkzeugen unter einer
einheitlichen, dunklen Oberfläche. Sie deckt den gesamten Bogen ab — von der **Reconnaissance**
über **Web-, WLAN- und Passwort-Tests** bis zur **defensiven Härtung des eigenen Systems**,
**Schwachstellen-Audits** und **EDR-/Detection-Tests**. Befunde lassen sich modulübergreifend in
einen **Report** überführen.

Die Suite ist als persönliches Sicherheits-Toolkit konzipiert: Sie hilft dir, dein eigenes System
zu verstehen, zu testen und gezielt abzusichern.

## Highlights

- **Zwei Säulen — offensiv und defensiv** in einer Anwendung
- **27 Module** thematisch in 10 Kategorie-Tabs gruppiert
- **Reporting-Integration**: Audit-Befunde per Klick als Findings in den Bericht (Markdown/HTML/TXT)
- **Read-only Defensive-Audits**: zeigen Schwachstellen auf, ändern aber nichts am System
- **Reversible Angriffstests**: EDR-/Detection-Simulationen räumen sich selbst wieder auf
- Einheitliches **Catppuccin-Mocha-Theme**, Tab-Icons, Aktivitäts-Log, globale Ziel-Leiste

## Schnellnavigation

| Bereich | Inhalt |
|---------|--------|
| [[Installation]] | Voraussetzungen, Setup, Tool-Erkennung |
| [[Schnellstart]] | In 5 Minuten zum ersten Scan |
| [[Modul-Übersicht]] | Alle 27 Module im Überblick |
| [[Recon]] · [[WLAN]] · [[Passwörter]] | Offensive Module |
| [[Härtung]] · [[Vuln-Scan]] · [[Angriffstests]] · [[Forensik]] | Defensive & Test-Module |
| [[Reporting]] | Findings dokumentieren und exportieren |
| [[Architektur]] | Aufbau, BaseModule, eigene Module |
| [[Konfiguration]] | Einstellungen, API-Keys, Tool-Pfade |
| [[Sicherheitshinweise]] | Rechtlicher Rahmen & verantwortungsvoller Einsatz |
| [[FAQ]] · [[Changelog]] | Häufige Fragen & Versionsverlauf |

## Auf einen Blick

```
┌─ Recon ──────────┐ ┌─ WLAN ────────┐ ┌─ Passwörter ──┐
│ Netzwerk · OSINT │ │ WiFi/WPA      │ │ Passwörter    │
│ Web · Exploits   │ │ Handshake     │ │ Wordlists     │
│ Live Capture     │ │ PMKID         │ │ Secrets       │
└──────────────────┘ │ Isolation     │ └───────────────┘
                     └───────────────┘
┌─ Härtung ────────┐ ┌─ Angriffstests ─────────┐ ┌─ Forensik ──┐
│ Hardening        │ │ Privesc · Exposure      │ │ Integrität  │
│ Konten           │ │ Vuln-Scan · EDR-Tests   │ │ Event-Logs  │
│ Firewall · AV/EDR│ │ Passwort-Audit          │ └─────────────┘
└──────────────────┘ └─────────────────────────┘
        + Dashboard · Reporting · Einstellungen · Hilfe
```

---

Entwickelt von **Yanis Ameseder**.
