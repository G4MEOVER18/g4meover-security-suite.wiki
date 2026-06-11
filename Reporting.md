# Reporting

Das Reporting-Modul sammelt alle Befunde an einem Ort und erzeugt daraus einen professionellen
Bericht. Die Audit-Module der Suite können ihre Ergebnisse **per Klick** direkt als Findings
übergeben.

## Tab „Findings"

Findings-Manager zur Dokumentation von Schwachstellen mit:
- **Titel**
- **Schweregrad** (Kritisch / Hoch / Mittel / Niedrig / Info)
- **Beschreibung**
- **Beweis** (URL oder Screenshot-Pfad)

Findings lassen sich manuell anlegen oder kommen automatisch aus den Audit-Modulen
([[Härtung|Hardening]], [[Angriffstests|Privesc]], [[Vuln-Scan]], [[Passwörter|Secrets]],
[[Härtung|Konten]], [[Härtung|Firewall]], EDR-Tests, Exposure, Integrität). Doppelte Einträge
werden automatisch übersprungen.

## Tab „Timeline"

Automatisch protokollierte Session-Aktivität (welche Module wann ausgeführt wurden). Manuelle
Einträge sind ergänzbar. Die Timeline wird in den Bericht eingebettet.

## Tab „Report generieren"

Erzeugt aus Zusammenfassung, Empfehlungen, Findings und Timeline einen vollständigen Bericht in
drei Formaten:

- **Markdown** (`.md`)
- **HTML** (mit CSS-Styling im Suite-Design)
- **Plain-Text** (`.txt`)

Zusätzlich lässt sich ein **Screenshot** des aktuellen Fensters speichern.

## Empfohlener Ablauf

```
Audits ausführen → „An Reporting" je Modul → Findings prüfen/ergänzen
   → Zusammenfassung & Empfehlungen schreiben → Report generieren
```

---

Siehe auch: [[Modul-Übersicht]] · [[Schnellstart]]
