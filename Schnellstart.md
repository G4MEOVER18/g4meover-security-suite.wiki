# Schnellstart

Diese Seite bringt dich in fünf Minuten von der Installation zum ersten sinnvollen Ergebnis.

## 1. Suite starten

Starte `G4MEOVER_Suite.exe` oder `python openclaw_suite.py`. Es öffnet sich das Hauptfenster mit
der Kategorie-Tableiste oben, einer globalen **Ziel-Leiste** (IP / Domain / CIDR) und der
**Statusleiste** mit Aktivitäts-Anzeige und Tool-Zähler.

## 2. Das eigene System prüfen (defensiv)

Der schnellste Mehrwert entsteht defensiv — alle folgenden Module sind **read-only**:

1. Tab **Härtung → Hardening** → *Audit starten*: liefert einen Ampel-Score über BitLocker,
   Defender, Firewall, UAC, SMBv1, RDP u. v. m.
2. Tab **Härtung → Firewall** → *Firewall-Audit starten*: zeigt eingehende Allow-Regeln und nach
   außen exponierte Dienste.
3. Tab **Angriffstests → Vuln-Scan** → *Schwachstellen-Check*: prüft, ob bekannte Windows-Lücken
   (EternalBlue, Follina, PrintNightmare …) auf deinem System gepatcht sind.
4. Tab **Angriffstests → Privesc** → *Privesc-Audit*: findet lokale Privilege-Escalation-Vektoren.

Jeden Befund kannst du mit **„An Reporting"** in den Bericht übernehmen.

## 3. Ein Netzwerk-Recon durchführen (offensiv)

1. Trage in der **Ziel-Leiste** oben eine IP oder ein CIDR ein (z. B. `192.168.0.0/24`) und klicke
   *Alle setzen*.
2. Tab **Recon → Netzwerk** → Profil wählen (z. B. *Quick Scan* oder *Service Detection*) →
   *Scan starten*.
3. Ergebnisse erscheinen in der Treeview (Host/Port/Protokoll/Dienst) und lassen sich als JSON/TXT
   exportieren.

## 4. Bericht erzeugen

1. Tab **Reporting → Findings**: gesammelte Befunde prüfen/ergänzen.
2. Tab **Reporting → Report generieren** → Zusammenfassung + Empfehlungen eintragen →
   *Markdown / HTML / Text generieren*.

## Tipp: Reihenfolge eines typischen Self-Assessments

```
Hardening  →  Konten  →  Firewall  →  Vuln-Scan  →  Privesc  →  Exposure
   →  Secrets  →  AV/EDR-Test  →  Event-Logs  →  Reporting
```

Damit hast du in einem Durchlauf einen vollständigen Überblick über die Sicherheitslage deines
Systems und einen exportierbaren Bericht.
