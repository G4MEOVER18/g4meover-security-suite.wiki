# Recon — Aufklärung

Die Recon-Kategorie bündelt die offensiven Aufklärungs-Module: Netzwerk-Scanning, OSINT,
Web-Applikationstests, Exploit-Recherche und Live-Paketmitschnitt.

> ⚠️ Setze diese Module nur gegen Ziele ein, für die du eine **ausdrückliche Erlaubnis** hast.

## Netzwerk

nmap- und Masscan-Frontend mit acht vordefinierten Profilen (u. a. Quick-Scan, Full-TCP,
Service-Detection, Aggressive, UDP-Top-Ports). Ergebnisse landen in einer Treeview
(Host · Port · Protokoll · Status · Dienst) und lassen sich als **JSON** oder **TXT** exportieren.
Eine History speichert vergangene Scans. Der **Masscan Quick-Sweep** deckt typische Ports
(`1-1024,3306,3389,5432,8080,8443`) mit hoher Geschwindigkeit ab.

**Workflow:** Ziel in der globalen Ziel-Leiste setzen → Profil wählen → *Scan starten* → Ergebnisse
exportieren oder direkt als Finding übernehmen.

## OSINT

Open-Source-Intelligence-Sammlung zu einem Ziel:
- **WhoIs** und **DNS**-Records
- **Geo-IP** über ip-api.com
- **Subdomain-Enumeration** über crt.sh (Certificate Transparency)
- **Shodan**-Lookup (API-Key in den [[Konfiguration|Einstellungen]])
- **OUI/BSSID**-Auflösung von MAC-Adressen

## Web-Testing

Werkzeugkasten für Web-Applikationstests:
- **gobuster / feroxbuster** — Directory- und Datei-Brute-Force (rekursiv)
- **nikto** — bekannte Web-Schwachstellen
- **sqlmap** — SQL-Injection
- **Tech-Fingerprint** — eingesetzte Technologien erkennen

## Exploits

Exploit-Recherche ohne das Ziel zu berühren:
- **searchsploit** — lokale ExploitDB-Suche
- **NIST-NVD-CVE-Suche** — offizielle Schwachstellendatenbank, zeigt CVSS-Score, betroffene Software
  und Referenzen (kein API-Key nötig)
- **Metasploit-Quickstart** — Schnellzugriff auf die Konsole

## Live Capture

Live-Paketmitschnitt mit **tshark**:
- Interface-Auswahl und **BPF-Filter**
- farbcodierte Paket-Tabelle nach Protokoll
- **Display-Filter** auf gespeicherte PCAP-Dateien
- Mitschnitt als **PCAP** speichern

---

Siehe auch: [[WLAN]] · [[Passwörter]] · [[Reporting]]
