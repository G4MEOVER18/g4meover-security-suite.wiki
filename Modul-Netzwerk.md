# Modul: Netzwerk-Scanner

**Tab 2** · Tools: `nmap`, `masscan`

---

## Übersicht

Der Netzwerk-Tab ist das zentrale Aufklärungsmodul. Er bietet 8 vorkonfigurierte nmap-Profile sowie einen Masscan Quick-Sweep für schnelle Port-Discovery auf großen IP-Bereichen.

---

## nmap-Scan-Profile

| Profil | nmap-Flags | Zweck |
|--------|-----------|-------|
| **Host-Discovery** | `-sn -T4` | Welche Hosts sind erreichbar? (kein Port-Scan) |
| **Quick** | `-T4 -F` | Die 100 häufigsten Ports, schnell |
| **Standard** | `-T4 -sV -sC` | Ports + Dienst-Version + Default-Scripts |
| **Stealth** | `-sS -T2 -p 22,80,443,445,3389,8080` | SYN-Scan, langsam, weniger auffällig |
| **Full** | `-T4 -sV -sC -O -p- --open` | Alle 65535 Ports, OS-Erkennung |
| **Schwachstellen** | `-T4 -sV --script vuln` | NSE-Vulnerability-Scripts |
| **UDP-Scan** | `-sU -T3 --top-ports 100` | Top-100 UDP-Ports |
| **Custom** | *(eigene Flags)* | Freie Eingabe |

### Custom-Modus

Im Custom-Profil können beliebige nmap-Argumente eingegeben werden:

```
-sV -p 22,80,443 --script=ssh-auth-methods
```

---

## Masscan Quick-Sweep

Masscan ist deutlich schneller als nmap für reine Port-Discovery auf großen Netzen.

**Standardkonfiguration:**
- Ports: `1-1024, 3306, 3389, 5432, 8080, 8443`
- Rate: `1000 Pakete/Sekunde`
- Ergebnisse werden in den nmap-Treeview übernommen

**Wichtig:** Masscan erfordert Administrator-Rechte (Raw-Socket-Zugriff).

---

## Ergebnis-Treeview

Die Scan-Ergebnisse werden in einer Baumansicht dargestellt:

```
Host: 192.168.1.1
  ├── 22/tcp   open   ssh      OpenSSH 8.2
  ├── 80/tcp   open   http     nginx 1.18.0
  └── 443/tcp  open   https    nginx 1.18.0

Host: 192.168.1.100
  └── 3389/tcp open   rdp      Microsoft Terminal Services
```

**Farbcodierung im Output-Log:**
- `grün` – offene Ports, gefundene Hosts
- `rot` – Fehler, geschlossene Hosts
- `orange` – gefilterte Ports
- `gelb` – Warnungen

---

## Export

Scan-Ergebnisse können exportiert werden:

| Format | Inhalt |
|--------|--------|
| **JSON** | Strukturierter Export: Host → Ports → Dienste |
| **TXT** | Lesbarer Plaintext-Bericht |

Exportiert in den konfigurierten **Workspace** (Standard: `C:\Users\...\pentest`).

---

## Globaler Ziel-Context

Das **Ziel**-Feld (oben in der Toolbar) ist global: Wird es gesetzt, übernehmen alle Module diesen Wert. Der Netzwerk-Tab synchronisiert sein lokales Ziel-Feld automatisch mit dem globalen Wert.

---

## Typische Verwendung

```
# 1. Schnelle Host-Discovery
Ziel: 192.168.1.0/24
Profil: Host-Discovery (-sn)

# 2. Standard-Scan interessanter Hosts
Ziel: 192.168.1.1,192.168.1.100
Profil: Standard (-T4 -sV -sC)

# 3. Vollständiger Scan eines einzelnen Hosts
Ziel: 192.168.1.1
Profil: Full (-sV -sC -O -p-)

# 4. Schwachstellen-Check
Profil: Schwachstellen (--script vuln)
```

---

## Hinweise

- **Stealth-Scan** (`-sS`) erfordert Administrator-Rechte für Raw-Socket-Zugriff
- Bei `Full`-Scan (alle 65535 Ports) Laufzeit: 5–30 Minuten je nach Ziel
- Masscan kann bei zu hoher Rate (`--rate`) Netzwerkgeräte überlasten
- nmap-Scripts (`-sC`, `--script vuln`) können IDS/IPS auslösen
