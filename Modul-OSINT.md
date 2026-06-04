# Modul: OSINT & Recon

**Tab 8** · APIs: Shodan, ip-api.com, crt.sh · Tools: whois, nslookup

---

## Übersicht

Das OSINT-Modul aggregiert passive Reconnaissance-Quellen: WhoIs, DNS-Lookups, IP-Geolokalisierung, SSL-Zertifikat-Transparenz für Subdomains, Shodan-Suche und OUI/BSSID-Lookup.

---

## WhoIs

Registrar-Informationen zu Domains und IP-Adressen:

```
Domain: example.com
Registrar: GoDaddy
Registrant: [redacted für GDPR]
Created: 2000-01-01
Expires:  2025-01-01
Name Servers: ns1.example.com, ns2.example.com
```

**Intern:** `whois`-Befehl oder Python-`whois`-Bibliothek.

---

## DNS-Lookup

Fragt alle gängigen DNS-Record-Typen ab:

| Record | Bedeutung |
|--------|----------|
| `A` | IPv4-Adresse |
| `AAAA` | IPv6-Adresse |
| `MX` | Mail-Server |
| `NS` | Name-Server |
| `TXT` | SPF, DKIM, Domain-Verification |
| `CNAME` | Alias |
| `SOA` | Zone-Authority |
| `PTR` | Reverse-DNS |

Zone-Transfer-Versuch (`AXFR`) wird ebenfalls durchgeführt – falls der Server es erlaubt, werden alle Records der Zone aufgelistet.

---

## IP-Geolokalisierung

Nutzt **ip-api.com** (kostenlos, kein API-Key nötig):

```json
{
  "ip": "8.8.8.8",
  "country": "United States",
  "region": "California",
  "city": "Mountain View",
  "isp": "Google LLC",
  "as": "AS15169 Google LLC",
  "lat": 37.4192,
  "lon": -122.0574
}
```

**Raten-Limit:** 45 Anfragen/Minute (kostenloses Tier).

---

## crt.sh – Subdomain-Enumeration

Durchsucht die **Certificate Transparency Logs** nach SSL-Zertifikaten für eine Domain:

```
https://crt.sh/?q=%25.example.com&output=json
```

Gibt alle Subdomains zurück, für die jemals ein öffentliches SSL-Zertifikat ausgestellt wurde – auch für interne/vergessene Subdomains.

**Beispielausgabe:**
```
mail.example.com
api.example.com
dev.example.com        ← oft vergessene Dev-Umgebung
staging.example.com
admin-old.example.com  ← oft nicht mehr gewartet
```

---

## Shodan

Shodan ist eine Suchmaschine für mit dem Internet verbundene Geräte.

**Voraussetzung:** Shodan API-Key in Einstellungen eintragen.

### Suche nach IP

```
GET https://api.shodan.io/shodan/host/{ip}?key={apikey}
```

Liefert:
- Offene Ports und Dienste
- Geolokation
- Betriebssystem
- Hostnames
- Vulnerabilities (aus CVE-Datenbank)
- Banner-Informationen (HTTP-Header, FTP-Banner, SSH-Fingerprint)

### Suche nach Query

```
product:"Apache httpd" country:"DE" port:80
org:"Deutsche Telekom" port:22
```

Shodan-Suchfilter (Auswahl):

| Filter | Beispiel |
|--------|---------|
| `country` | `country:DE` |
| `city` | `city:"Berlin"` |
| `port` | `port:3389` |
| `org` | `org:"Amazon"` |
| `product` | `product:"nginx"` |
| `vuln` | `vuln:CVE-2021-44228` |
| `os` | `os:"Windows Server 2019"` |
| `ssl.cert.subject.cn` | `ssl.cert.subject.cn:example.com` |

---

## OUI / BSSID-Lookup

Erkennt den Hersteller eines Netzwerkgeräts anhand der MAC-Adresse (OUI = Organizationally Unique Identifier):

```
00:1A:2B:xx:xx:xx → Cisco Systems
B8:27:EB:xx:xx:xx → Raspberry Pi Foundation
DC:A6:32:xx:xx:xx → Raspberry Pi Trading
```

Die interne OUI-Datenbank (`utils/oui_mini.py`) enthält die häufigsten Hersteller-Präfixe. Auch SSID-Pattern-Matching für bekannte Router-Modelle.

---

## Typischer OSINT-Workflow

```
Ziel: example.com

1. WhoIs → Registrar, Registrant (falls nicht redacted), Name-Server
2. DNS  → Alle Records, Zone-Transfer versuchen
3. crt.sh → Subdomains via Certificate Transparency
4. IP-Geo → Hosting-Provider und Land
5. Shodan → Offene Ports, Banner, bekannte Vulnerabilities
6. Ergebnisse → Reporting-Tab dokumentieren
```
