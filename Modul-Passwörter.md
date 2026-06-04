# Modul: Passwörter

**Tab 6** · Tools: `hashcat`, `john`, `hydra` · API: VirusTotal v3

---

## Übersicht

Das Passwort-Modul fasst alle Credential-Angriffe in einem Tab zusammen und gliedert sich in 6 Sub-Tabs:

| Sub-Tab | Funktion |
|---------|----------|
| **hashcat** | GPU-beschleunigtes Hash-Cracking |
| **John the Ripper** | CPU-Hash-Cracking, vielseitige Formate |
| **Hydra** | Online-Brute-Force (SSH, FTP, HTTP, ...) |
| **Hash-Identify** | Hash-Typ erkennen |
| **Credential-Store** | Gefundene Credentials speichern |
| **VirusTotal** | Hash / URL / IP-Lookup |

---

## hashcat

### Unterstützte Hash-Modi (Auswahl)

| Hash-Typ | `-m` Wert |
|----------|----------|
| MD5 | 0 |
| SHA-1 | 100 |
| SHA-256 | 1400 |
| bcrypt | 3200 |
| NTLM | 1000 |
| NetNTLMv2 | 5600 |
| WPA/WPA2 | 22000 |
| Kerberoasting | 13100 |

### Angriffsmodi

- **`-a 0`** – Dictionary (Wordlist)
- **`-a 1`** – Combination (zwei Wordlists)
- **`-a 3`** – Bruteforce/Mask (`?l?u?d?s` für Klassen)
- **`-a 6`** – Hybrid Wordlist + Mask
- **`-a 7`** – Hybrid Mask + Wordlist

---

## John the Ripper

Besonders geeignet für:
- Unix-Shadow-Hashes (`/etc/shadow`)
- Office-Dokument-Passwörter
- ZIP/RAR-Archive
- Windows SAM-Hashes

```bash
john --wordlist=rockyou.txt --format=sha512crypt hashes.txt
john --show hashes.txt
```

---

## Hydra – Online Brute-Force

### Unterstützte Protokolle

`ssh`, `ftp`, `telnet`, `smtp`, `pop3`, `imap`, `http-get`, `http-post-form`, `rdp`, `smb`, `mysql`, `mssql`, `postgres`, `vnc`

### Konfiguration im Tab

- **Ziel** – IP oder Hostname
- **Port** – Standard wird automatisch gesetzt
- **Benutzerliste** – Datei oder einzelner Benutzer
- **Passwortliste** – Wordlist-Pfad
- **Tasks** – Parallelität (`-t`, Standard: 4)
- **Zusatz-Flags** – z.B. `-e nsr` (leeres/umgekehrtes PW testen)

---

## Hash-Identify

Analysiert einen Hash-String und erkennt den wahrscheinlichsten Hash-Typ:

```
5d41402abc4b2a76b9719d911017c592
→ MD5 (100% sicher)
→ MD4 (möglich)
→ Double MD5 (möglich)
```

Nutzt Länge, Zeichen-Set und bekannte Präfixe zur Erkennung.

---

## Credential-Store

Speichert gefundene Credentials in einer lokalen Datenbank:

| Feld | Beschreibung |
|------|-------------|
| Ziel | IP / Hostname |
| Dienst | SSH, FTP, HTTP, ... |
| Benutzer | Username |
| Passwort | Gefundenes Passwort |
| Hash | Original-Hash (optional) |
| Datum | Zeitstempel |

Exportierbar als JSON oder CSV.

---

## VirusTotal-Lookup

### Endpoint: VirusTotal API v3

Unterstützte Abfrage-Typen:

| Typ | API-Endpoint | Beispiel |
|-----|-------------|---------|
| **Hash** | `/api/v3/files/{hash}` | MD5, SHA-1, SHA-256 |
| **URL** | `/api/v3/urls/{url_id}` | `http://example.com` |
| **IP** | `/api/v3/ip_addresses/{ip}` | `1.2.3.4` |

### Anzeige

**AV-Erkennungen Treeview:**

| AV-Engine | Ergebnis | Kategorie |
|-----------|---------|----------|
| Kaspersky | `Trojan.GenericKD.123` | malicious |
| Bitdefender | — | undetected |
| Windows Defender | `Trojan:Win32/...` | malicious |

**Zusammenfassungs-Panel:**
- Erkennungen / Gesamt-Scanner (z.B. `12 / 72`)
- Scan-Datum
- Dateiname (bei Hash-Lookup)
- Dateigröße

### API-Key einrichten

1. **Einstellungen → API-Keys → VirusTotal API-Key** eintragen
2. VirusTotal Free-Tier: 4 Anfragen/Minute, 500/Tag
3. API-Key im VirusTotal-Tab kann auch direkt eingegeben werden (Augensymbol zum Ein-/Ausblenden)

### HTTP 404-Verhalten

Wenn der Hash unbekannt ist, zeigt die Suite: `Hash nicht bekannt (unbekannte Datei bei VirusTotal)`.

---

## Tipps

- Für WPA-Hashes: Workflow in [[Modul-WiFi-WPA]] nutzen (bessere PCAP-Integration)
- Für Wortlisten-Erstellung: [[Modul-Wordlist-Manager]] nutzen
- Hashcat läuft am schnellsten mit dedizierter NVIDIA/AMD GPU
- Bei bcrypt (`-m 3200`) ist auch GPU sehr langsam; John mit `--fork` auf CPU sinnvoll
