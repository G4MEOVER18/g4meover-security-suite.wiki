# Modul: Web-Testing

**Tab 7** · Tools: `gobuster`, `feroxbuster`, `nikto`, `sqlmap`, `whatweb`

---

## Übersicht

Das Web-Testing-Modul deckt die wichtigsten Angriffsphasen gegen Webapplikationen ab: Directory-Bruteforce, Schwachstellen-Scan, SQL-Injection und Tech-Fingerprinting.

---

## Directory / Vhost Brute-Force

### gobuster

```bash
gobuster dir -u http://target -w /wordlists/directory-list.txt \
  [-t 50] [-x php,html,txt] [-k] [-c "session=abc"]
```

**Konfiguration im Tab:**

| Option | Beschreibung |
|--------|-------------|
| Modus | `dir` (Verzeichnisse), `vhost` (virtuelle Hosts), `dns` (Subdomains) |
| Wordlist | Pfad zur Wordlist |
| Erweiterungen | Kommasepariert: `php,html,bak,txt` |
| Threads | Parallelität (Standard: 20, max: 200) |
| Status-Codes | Zu zeigen (Standard: `200,204,301,302,307`) |
| Cookie | Session-Cookie |
| Proxy | HTTP-Proxy |

### feroxbuster

Rust-basierte Alternative zu gobuster – **rekursiv** und mit automatischer Tiefenerkennung.

```bash
feroxbuster -u http://target -w /wordlists/raft-medium.txt \
  --depth 3 --threads 50 --filter-status 404
```

**Besonderheiten:**
- Automatische Rekursion in gefundene Unterverzeichnisse
- Smart-Filter gegen "False Positives"
- Echtzeit-Fortschrittsanzeige

---

## Nikto – Vulnerability Scanner

Scannt Webserver auf bekannte Schwachstellen, Fehlkonfigurationen und veraltete Software:

```bash
nikto -h http://target [-p 80] [-ssl] [-useproxy http://127.0.0.1:8080]
```

**Prüft unter anderem:**
- Veraltete Server-Software (Apache, nginx, IIS)
- Default-Credentials auf Admin-Panels
- Unsichere HTTP-Header (X-Frame-Options, CSP, HSTS)
- Bekannte anfällige Skripte und Pfade
- Directory-Listing
- CGI-Schwachstellen

**Output-Format:** Plaintext, direkt im Log-Widget angezeigt.

---

## sqlmap – SQL-Injection

Automatisiertes SQL-Injection-Testing:

```bash
sqlmap -u "http://target/page?id=1" \
  [--dbs] [--tables] [--dump] \
  [--level=3] [--risk=2] \
  [--proxy http://127.0.0.1:8080]
```

**Konfiguration im Tab:**

| Option | Beschreibung |
|--------|-------------|
| URL | Ziel-URL mit Parameter: `?id=1` |
| POST-Daten | Für POST-Requests: `user=admin&pass=test` |
| Cookie | Session-Cookie |
| Level | Testtiefe 1–5 (Standard: 1) |
| Risk | Risiko-Level 1–3 (Standard: 1) |
| Datenbank ausgeben | `--dbs` – alle Datenbanken |
| Tabellen ausgeben | `--tables` |
| Dump | `--dump` – Inhalte extrahieren |

**Wichtig:** sqlmap kann bei zu aggressiven Einstellungen (`--level=5 --risk=3`) den Ziel-Server stark belasten.

---

## Tech-Fingerprinting

### whatweb

Erkennt verwendete Technologien einer Webseite:

```bash
whatweb http://target [--aggression 3]
```

**Erkennt:**
- CMS (WordPress, Joomla, Drupal)
- Server-Software und Versionen
- JavaScript-Frameworks (jQuery, React, Angular)
- Programmiersprachen
- Analytics-Tools
- Server-Land (IP-Geolocation)

### Eingebauter Tech-Fingerprint

Zusätzlich ein leichtgewichtiger Python-basierter Fingerprint der HTTP-Response-Header:

| Header | Erkennung |
|--------|----------|
| `Server` | Apache/2.4.41, nginx/1.18.0, IIS/10.0 |
| `X-Powered-By` | PHP/7.4.3, ASP.NET |
| `X-Generator` | WordPress, Drupal |
| `Set-Cookie` | PHPSESSID (PHP), JSESSIONID (Java) |

---

## HTTP-Proxy-Integration

Alle Web-Module unterstützen den konfigurierten HTTP-Proxy (Einstellungen → Proxy):

```
http://127.0.0.1:8080
```

Damit können alle Requests durch **Burp Suite** oder **mitmproxy** geleitet und dort analysiert werden.

---

## Typischer Web-Pentest-Workflow

```
1. Tech-Fingerprint
   → Welches CMS, welcher Server, welche Sprache?

2. Directory-Bruteforce (gobuster/feroxbuster)
   → Versteckte Pfade, Admin-Panels, Backup-Dateien

3. Nikto-Scan
   → Bekannte Schwachstellen, Fehlkonfigurationen

4. Parameter-Analyse (manuell oder über Proxy)
   → URL-Parameter mit sqlmap testen

5. Findings in Reporting-Tab dokumentieren
```
