# Modul: Reporting

**Tab 13**

---

## Übersicht

Das Reporting-Modul dient zur strukturierten Dokumentation von Pentest-Findings und zum Export als professioneller Bericht.

---

## Sub-Tabs

### 1. Findings

Zentrales Finding-Management mit Formular und Treeview.

**Neues Finding erfassen:**

| Feld | Beschreibung | Beispiel |
|------|-------------|---------|
| **Titel** | Kurzbezeichnung der Schwachstelle | `EternalBlue auf DC-01` |
| **Schweregrad** | Dropdown: Kritisch / Hoch / Mittel / Niedrig / Info | `Kritisch` |
| **Beschreibung** | Detaillierte Beschreibung, Angriffsvector | Freitext |
| **Beweis** | URL, Screenshot-Pfad oder Hash | `C:\pentest\screenshots\eternalblue.png` |

**Schweregrad-Farbcodierung:**

| Schweregrad | Farbe |
|-------------|-------|
| Kritisch | Rot |
| Hoch | Orange |
| Mittel | Gelb |
| Niedrig | Grün |
| Info | Blau |

**Buttons:**
- **Finding hinzufügen** – Speichert das Finding in der Session-Liste
- **Ausgewähltes löschen** – Entfernt markiertes Finding

---

### 2. Timeline

Chronologische Ansicht aller Aktivitäten der aktuellen Pentest-Session:

```
[08:30:15] Netzwerk-Scan 192.168.1.0/24 gestartet
[08:31:02] Host 192.168.1.1 gefunden (22/tcp, 80/tcp, 443/tcp)
[08:45:33] gobuster auf http://192.168.1.50 gestartet
[08:52:11] /admin gefunden (HTTP 200)
[09:10:00] Finding: Admin-Panel ohne Auth – Kritisch
```

Die Timeline wird automatisch aus dem Activity-Log des Dashboards befüllt.

---

### 3. Export

**Unterstützte Formate:**

#### Markdown (.md)

Strukturierter Bericht für Git-Repos, Obsidian, oder weitere Bearbeitung:

```markdown
# Pentest-Bericht – [Datum]

## Zusammenfassung
- Kritisch: 1 Finding(s)
- Hoch: 2 Finding(s)
- Mittel: 3 Finding(s)

## Findings

### KRITISCH – EternalBlue auf DC-01
**Beschreibung:** [...]
**Beweis:** [Pfad zu Screenshot]
**CVE:** CVE-2017-0144
**CVSS:** 9.3
```

#### HTML (.html)

Druckfertiger Bericht mit:
- G4MEOVER-Logo und Datum im Header
- Farb-coded Severity-Badges
- Eingebettete Screenshots (Base64)
- Professionelles CSS-Layout

#### Plaintext (.txt)

Minimalformat für Copy-Paste oder E-Mail.

**Screenshot-Funktion:**

`Screenshot erstellen`-Button macht einen Screenshot des aktuellen Anwendungsfensters und speichert ihn in den Workspace. Kann direkt als Beweis zu einem Finding hinzugefügt werden.

---

## Empfohlene Dokumentations-Praxis

```
Für jedes Finding:
1. Titel: Kurz, spezifisch (nicht "SQL Injection" sondern
   "Blind SQL-Injection im Login-Parameter ?user=")
2. Schweregrad: Nach CVSS-v3-Kriterien wählen
3. Beschreibung:
   - Was ist die Schwachstelle?
   - Welcher Angriffsvektor?
   - Welche Auswirkungen?
   - Reproduktionsschritte
4. Beweis: Screenshot, HTTP-Request/Response, Tool-Output
5. Empfehlung: Wie beheben?
```

---

## Export-Workflow

```
1. Alle Findings dokumentiert?
2. Export → Format wählen (HTML für Kunden, MD für eigenes Archiv)
3. Ausgabepfad im Workspace wählen
4. Datei öffnen / an Kunden senden
```
