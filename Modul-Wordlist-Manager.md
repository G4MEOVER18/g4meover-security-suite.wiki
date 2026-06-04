# Modul: Wordlist-Manager

**Tab 11** · Tools: `hashcat` (optional) · Phase 5

---

## Übersicht

Der Wordlist-Manager ist eine vollständige Werkzeugsammlung für die Vorbereitung und Verwaltung von Passwortlisten. Alle grundlegenden Operationen laufen **Python-intern** ohne externe Tools.

---

## Sub-Tabs

### 1. Manager

Analysiert eine einzelne Wordlist und führt Filter/Deduplizierung durch.

**Analysefelder:**

| Feld | Beschreibung |
|------|-------------|
| Datei | Quelldatei |
| Zeilen gesamt | Gesamtanzahl Zeilen |
| Eindeutig | Einzigartige Einträge |
| Dateigröße | In KB/MB |
| Kürzeste | Kürzestes Passwort |
| Längste | Längstes Passwort |

**Optionen:**

| Option | Effekt |
|--------|--------|
| **Duplikate entfernen** | `seen = set()` – jeder Eintrag nur einmal |
| **Sortieren (A-Z)** | Alphabetische Sortierung |
| **Kleinschreibung** | Alles in lowercase |

**Längenfilter:**
- `Min. Länge` – Einträge kürzer als N werden entfernt
- `Max. Länge` – Einträge länger als N werden entfernt
- `0` = kein Filter

**Buttons:**
- `Analysieren` – Statistiken anzeigen (keine Datei schreiben)
- `Verarbeiten & Speichern` – Gefilterte Datei schreiben

---

### 2. Kombinieren

Fasst mehrere Wordlisten in einer zusammen.

**Workflow:**
1. Dateien über **Hinzufügen**-Button auswählen (Mehrfachauswahl möglich)
2. Ausgabedatei festlegen
3. Optionen: Deduplizieren, Sortieren
4. **Kombinieren** klicken

**Intern:**
```python
seen = set()
with open(output, "w") as out:
    for path in file_list:
        for line in open(path):
            word = line.strip()
            if word and word not in seen:
                seen.add(word)
                out.write(word + "\n")
```

---

### 3. Regeln / Mutationen

Wendet hashcat-Regeln auf eine Wordlist an und generiert mutierte Varianten.

**Preset-Regeln:**

| Preset | Datei | Effekt |
|--------|-------|--------|
| best64 | `best64.rule` | 64 häufig verwendete Mutationen |
| dive | `dive.rule` | Umfangreiche Mutationen |
| T0XlC | `T0XlC.rule` | Spezielle Leet-Speak-Regeln |
| d3ad0ne | `d3ad0ne.rule` | Community-Regeln |
| rockyou-30000 | `rockyou-30000.rule` | 30.000 Regeln |

**hashcat-Befehl (intern):**
```bash
hashcat --stdout -a 0 wordlist.txt -r best64.rule
```

Die Ausgabe enthält die originale Wordlist + alle mutierten Varianten.

**Eigene Regeln:**
Freies Textfeld für eigene hashcat-Regel-Syntax:
```
$1    → Passwort + "1" anhängen
^!    → "!" voranstellen
u     → Großschreibung
l     → Kleinschreibung
c     → Ersten Buchstaben groß
```

---

### 4. Crunch / Custom

Generiert Passwörter nach definierten Mustern.

#### Python-Crunch (intern, kein externes Tool nötig)

```python
import itertools
charset = "abcdefghijklmnopqrstuvwxyz0123456789"
length = 6
limit = 1_000_000

for combo in itertools.product(charset, repeat=length):
    password = "".join(combo)
    # → Ausgabedatei schreiben
```

**Konfiguration:**
- **Zeichensatz** – Vordefinierte Optionen oder benutzerdefiniert
- **Länge** – Passwortlänge (empfohlen: max. 8 für sinnvolle Dateigröße)
- **Limit** – Maximale Anzahl generierter Passwörter (0 = unbegrenzt)

**Größen-Warnung:**

| Länge | Nur Kleinbuchstaben (26) | + Ziffern (36) |
|-------|--------------------------|----------------|
| 4 | ~460 KB | ~1.7 MB |
| 6 | ~310 MB | ~2.8 GB |
| 8 | ~200 GB | ~3.6 TB |

**Limit immer setzen** bei langen Passwörtern!

#### Externer Crunch (optional)

Falls das Windows-Port von `crunch` installiert ist, kann es auch direkt aufgerufen werden:
```bash
crunch 6 8 abc123 -o wordlist.txt
```

---

## Zeichensatz-Definitionen

| Kürzel | Inhalt |
|--------|--------|
| `?l` | Kleinbuchstaben a-z |
| `?u` | Großbuchstaben A-Z |
| `?d` | Ziffern 0-9 |
| `?s` | Sonderzeichen !@#$... |
| `?a` | Alle druckbaren Zeichen |

---

## Empfohlene Wordlisten

| Liste | Größe | Quelle |
|-------|-------|--------|
| rockyou.txt | 14 Mio. | Standard, sehr effektiv |
| SecLists | variabel | [GitHub/danielmiessler](https://github.com/danielmiessler/SecLists) |
| hashesorg | 1,4 Mrd. | Premium |
| Weakpass | variabel | [weakpass.com](https://weakpass.com) |

Wordlisten unter `C:\wordlists\` ablegen für einfachen Zugriff.

---

## Hinweise

- Hashcat muss für Regel-Anwendung im PATH oder in den Einstellungen konfiguriert sein
- Python-Crunch ist bei kurzen Passwörtern (<= 6 Zeichen) ausreichend schnell
- Für WiFi-Cracking: Fertige Wordlist in [[Modul-WiFi-WPA]] oder [[Modul-Passwörter]] verwenden
