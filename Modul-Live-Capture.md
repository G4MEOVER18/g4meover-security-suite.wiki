# Modul: Live Capture

**Tab 10** · Tool: `tshark` · Phase 5

---

## Übersicht

Das Live-Capture-Modul ermöglicht Echtzeit-Paketerfassung direkt in der GUI. Pakete werden farbcodiert nach Protokoll dargestellt und können in eine PCAP-Datei gespeichert werden.

---

## Interface-Auswahl

Beim Start des Moduls wird `tshark -D` ausgeführt und alle verfügbaren Netzwerk-Interfaces aufgelistet:

```
1. \Device\NPF_{...}  (Realtek PCIe GbE, 192.168.1.x)
2. \Device\NPF_{...}  (Wi-Fi, 192.168.1.x)
3. \Device\NPF_Loopback  (Adapter for loopback traffic)
```

Das gewünschte Interface aus dem Dropdown wählen. Bei Ethernet: `Realtek`/`Intel` etc.; bei WLAN: das `Wi-Fi`-Interface.

**Hinweis:** tshark (Wireshark) muss mit Npcap installiert sein. Falls keine Interfaces erscheinen: Npcap neu installieren oder tshark als Administrator starten.

---

## BPF-Capture-Filter

Berkley Packet Filter (BPF) filtert Pakete **vor** der Erfassung – reduziert Overhead:

| Filter | Effekt |
|--------|--------|
| `host 192.168.1.1` | Nur Pakete von/zu dieser IP |
| `port 80 or port 443` | Nur HTTP/HTTPS |
| `not arp` | Kein ARP-Rauschen |
| `tcp and port 22` | Nur SSH |
| `net 192.168.1.0/24` | Ganzes Subnetz |

Leer lassen = alle Pakete erfassen.

---

## Pakettabelle

Die Echtzeit-Tabelle zeigt pro Paket:

| Spalte | Quelle | Beschreibung |
|--------|--------|-------------|
| Nr. | `frame.number` | Laufende Paketnummer |
| Zeit (s) | `frame.time_relative` | Sekunden seit Start |
| Quelle | `ip.src` | Quell-IP |
| Ziel | `ip.dst` | Ziel-IP |
| Protokolle | `frame.protocols` | Protokoll-Stack |
| Länge | `frame.len` | Paketgröße in Bytes |

### Protokoll-Farbcodierung

| Farbe | Protokolle |
|-------|-----------|
| Grün | `http`, `dns` |
| Gelb | `tls`, `ssl` |
| Orange | `icmp` |
| Lila | `arp` |
| Standard | alle anderen |

---

## tshark-Befehl (intern)

```bash
tshark -i <interface> -l -n \
  -T fields \
  -e frame.number \
  -e frame.time_relative \
  -e ip.src \
  -e ip.dst \
  -e frame.protocols \
  -e frame.len \
  -E separator=| \
  [-f "<BPF-Filter>"]
```

- `-l` – Line-buffered (sofortige Ausgabe)
- `-n` – Keine DNS-Auflösung (schneller)

---

## Paket-Limit

Im Optionen-Bereich kann ein Paket-Limit gesetzt werden (`0` = unbegrenzt). Bei Erreichen des Limits stoppt die Erfassung automatisch.

---

## PCAP speichern

**Speichern**-Button öffnet einen Datei-Dialog. Die bereits erfassten Pakete werden als `.pcapng` gespeichert:

```bash
tshark -i <interface> -w output.pcapng [-c <limit>] [-f "<filter>"]
```

Die gespeicherte PCAP kann direkt im Display-Filter-Bereich weiterverwendet werden.

---

## Display-Filter auf gespeicherte PCAP

Nachdem eine PCAP gespeichert wurde, kann sie mit einem Wireshark-Display-Filter gefiltert werden:

```bash
tshark -r saved.pcapng -Y "<display-filter>" \
  -T fields -e frame.number -e ip.src ...
```

**Beispiel-Display-Filter:**

| Filter | Ergebnis |
|--------|---------|
| `http.request` | Nur HTTP-Requests |
| `tcp.flags.syn == 1` | SYN-Pakete (Verbindungsaufbau) |
| `ip.addr == 8.8.8.8` | Kommunikation mit DNS-Server |
| `dns.qry.name contains "evil"` | DNS-Anfragen mit "evil" |
| `frame.len > 1000` | Große Pakete |

---

## Workflow: PCAP analysieren

```
1. Interface wählen
2. BPF-Filter setzen (optional)
3. Capture starten
4. Interessante Pakete sehen
5. Capture stoppen
6. PCAP speichern
7. Display-Filter anwenden → nur relevante Pakete anzeigen
8. PCAP für WiFi-Analyse in Tab 3 (WiFi/WPA) verwenden
```

---

## Hinweise

- Für WiFi-Monitor-Mode (802.11-Rohpakete): Separates USB-WLAN-Adapter mit Monitor-Mode-Support nötig
- tshark/Wireshark muss installiert sein: [wireshark.org](https://www.wireshark.org/download.html)
- Bei `Access denied`-Fehler: Suite als Administrator starten
- Die Interface-Namen in Wireshark und der Suite können abweichen; bei Unklarheit Interface-Beschreibung prüfen
