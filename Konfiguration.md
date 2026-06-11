# Konfiguration

Alle Einstellungen liegen im Tab **Einstellungen** und werden in `suite_config.json` gespeichert
(diese Datei enthält ggf. API-Keys und gehört **nicht** ins Versionskontrollsystem).

## Tool-Pfade

Die Suite erkennt externe Werkzeuge beim Start automatisch. Falls ein Tool nicht gefunden wird,
kannst du seinen Pfad manuell hinterlegen und die Erkennung neu anstoßen. Der **Tool-Zähler** in
der Statusleiste zeigt, wie viele der bekannten Werkzeuge verfügbar sind.

## API-Keys

| Dienst | Verwendung |
|--------|-----------|
| Shodan | OSINT-Lookups |
| VirusTotal | Hash-/URL-/IP-Reputationsabfragen |

Die NIST-NVD-CVE-Suche und der NVD-Live-Abruf benötigen **keinen** API-Key.

## Workspace

Verzeichnis für Ausgaben (Scan-Ergebnisse, PCAPs, FIM-Baselines, Reports). Standardmäßig ein
Unterordner im Benutzerprofil.

## Proxy

Optionaler Proxy für Web-Anfragen einzelner Module.

## Globale Ziel-Leiste

Im Header der Suite kannst du ein zentrales **Ziel** (IP / Domain / CIDR) setzen und mit *Alle
setzen* an die Module verteilen — praktisch, um nicht in jedem Modul dieselbe Zieladresse
einzutippen.

## Defender-Ausnahmen

Für das eigene Testsystem liegt dem Installer das Skript `installer/add_defender_exclusions.ps1`
bei. Es setzt Ausnahmen für die Tool-Verzeichnisse, Prozesse und einschlägige Dateiendungen.
Hinweise:
- erfordert **Administratorrechte**
- bei aktivem **Manipulationsschutz** (Tamper Protection) muss dieser einmalig deaktiviert werden,
  da Windows sonst jede programmatische Defender-Änderung blockiert — danach wieder aktivieren.

Siehe auch [[Sicherheitshinweise]].

---

Siehe auch: [[Installation]] · [[Architektur]]
