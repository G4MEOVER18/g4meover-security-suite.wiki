# Modul: Network Isolation Tester

**Tab 12** · Tools: `nmap` (optional) · Phase 5

---

## Übersicht

Der Network Isolation Tester prüft, ob Netzwerksegmente korrekt voneinander isoliert sind. Er testet unerwartete Erreichbarkeit zwischen Segmenten und scannt bekannte gefährliche Ports mit CVE-Referenzen.

---

## Sub-Tabs

### 1. Segment-Test

Prüft, ob Hosts aus isolierten Segmenten erreichbar sind – was bei korrekter Firewall-Konfiguration **nicht** möglich sein sollte.

**Konfiguration:**

| Feld | Beschreibung | Beispiel |
|------|-------------|---------|
| Eigenes Segment | Quell-Netz (CIDR oder einzelne IP) | `192.168.1.0/24` |
| Ziel-Segmente | Ein Ziel pro Zeile | `10.0.0.1`, `10.10.0.0/24`, `172.16.0.1` |
| Test-Methode | TCP-Connect oder ICMP-Ping | |
| Timeout | Verbindungs-Timeout in Sekunden | `2` |

**Test-Methoden:**

#### TCP-Connect (Port 80/443/22)

Versucht eine TCP-Verbindung auf Standard-Ports aufzubauen:

```python
socket.create_connection((host, port), timeout=timeout)
```

- **Kein Admin nötig**
- Testet Port 80 (HTTP), 443 (HTTPS), 22 (SSH) sequenziell
- Als `ERREICHBAR` gewertet wenn einer der Ports antwortet

#### ICMP Ping (via `nmap -sn`)

```bash
nmap -sn -n <target>
```

- **Admin empfohlen** für rohe ICMP-Pakete
- Sicherer für Hosts ohne offene TCP-Ports
- Fallback: `ping -n 1 -w <timeout_ms> <host>`

**Ergebnisfarben:**
- Rot – Host **erreichbar** (Isolation verletzt!)
- Grün – Host **nicht erreichbar** (korrekt isoliert)

---

### 2. Port-Scan (Gefährlich)

Scannt 24 bekannte kritische Ports mit CVE-Referenzen auf einem Zielhost.

**Gefährliche Ports (vollständige Liste):**

| Port | Dienst | Bekannte Schwachstellen |
|------|--------|------------------------|
| 21 | FTP | Anon-Login, Bounce-Attacks |
| 22 | SSH | Brute-Force, schwache Keys |
| 23 | Telnet | Klar-Text-Übertragung |
| 25 | SMTP | Open-Relay, User-Enumeration |
| 53 | DNS | Zone-Transfer CVE-1999-0532 |
| 80 | HTTP | diverse Web-Schwachstellen |
| 110 | POP3 | Klar-Text-Credentials |
| 139 | NetBIOS | SMB-Vorstadium |
| 143 | IMAP | Klar-Text-Credentials |
| 443 | HTTPS | SSL-Schwachstellen |
| 445 | SMB | **EternalBlue CVE-2017-0144**, EternalRed CVE-2017-7494 |
| 1433 | MSSQL | SA-Brute-Force |
| 1521 | Oracle DB | TNS-Listener-Angriffe |
| 3306 | MySQL | Auth-Bypass, Brute-Force |
| 3389 | RDP | **BlueKeep CVE-2019-0708**, DejaBlue CVE-2019-1181 |
| 4444 | Metasploit | Default-Listener |
| 5432 | PostgreSQL | Auth-Bypass |
| 5900 | VNC | Schwache Auth, kein Passwort |
| 6379 | Redis | Kein Auth, Command-Injection |
| 8080 | HTTP-Alt | Proxy, Admin-Panels |
| 8443 | HTTPS-Alt | Admin-Panels |
| 9200 | Elasticsearch | Keine Auth, Datenleck |
| 27017 | MongoDB | Keine Auth standardmäßig |
| 4848 | GlassFish | **Log4Shell CVE-2021-44228** |

**Scan-Methoden:**

#### Python TCP-Connect (Standard)

```python
socket.create_connection((target, port), timeout=1.5)
```

- Schnell, kein Admin nötig
- Erkennt offene TCP-Ports

#### nmap SYN-Scan (genauer)

```bash
nmap -sS -n --open -p<ports> <target>
```

- Erfordert Admin/Root
- Erkennt auch gefilterte vs. geschlossene Ports
- Stielftes SYN-Scanning

**Ergebnisse im Treeview:**

| Spalte | Beschreibung |
|--------|-------------|
| Port | Portnummer |
| Dienst | Bekannter Dienst-Name |
| Status | OFFEN (rot) / geschlossen |
| CVE-Referenzen | Zugehörige CVEs |

---

### 3. CVE-Referenz

Vollständige CVE-Tabelle aller bekannten Schwachstellen der 24 gescannten Ports – zur Dokumentation und schnellen Referenz während eines Pentests.

---

## Typischer Workflow

```
Szenario: Prüfen ob VLAN 10 (Management) von VLAN 20 (Clients) isoliert ist

1. Eigenes Segment: 192.168.20.0/24
2. Ziel-Segmente:
   10.0.0.1   (Management-Router)
   10.0.0.10  (Switch-Management)
   10.0.0.50  (Server)
3. Test-Methode: TCP-Connect
4. "Test starten"

→ Ergebnis: 10.0.0.10 ERREICHBAR
  → Firewall-Regel für VLAN 20 → VLAN 10 fehlt oder ist falsch konfiguriert
```

---

## Hinweise

- Der Isolation-Test prüft nur die Erreichbarkeit, nicht die Sicherheit der Dienste
- Für tiefere Analyse offener Ports: [[Modul-Netzwerk]] mit `--script vuln`
- CVE-Referenzen sind statisch eingebaut; für aktuelle NVD-Daten: [[Modul-Exploit-Research]]
- Bei Firewall mit Deep Packet Inspection kann TCP-Connect `OFFEN` liefern, obwohl der Dienst blockiert ist
