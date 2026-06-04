# Modul: WiFi / WPA-Cracking

**Tab 3** · Tools: `hashcat`, `tshark`, `hcxtools`

---

## Übersicht

Das WiFi/WPA-Modul deckt den gesamten Workflow zum Cracking von WPA/WPA2-Handshakes ab:

1. PCAP-Datei mit Handshake laden
2. Mit tshark in `.hc22000` (hashcat-Format) konvertieren
3. Hashcat mit konfigurierten Wordlisten und Regeln starten
4. Ergebnis im Potfile lesen

---

## PCAP → hc22000 Konvertierung

Der Konverter nimmt eine `.pcap` oder `.pcapng` mit einem WPA-Handshake und erzeugt daraus eine `.hc22000`-Datei, die hashcat direkt verarbeiten kann.

**Konvertierungsbefehl (intern):**
```bash
tshark -r input.pcap \
  -T fields \
  -e wlan.da -e wlan.sa -e wlan_mgt.ssid \
  -e eapol.keydes.key_info ...
```

Die Ausgabe wird in das `hc22000`-Format formatiert.

---

## PCAP-Inspector

Zeigt alle im PCAP enthaltenen:
- **BSSIDs** (Access Points, mit OUI-Lookup)
- **SSIDs** (Netzwerknamen)
- **Handshakes** (EAPOL-Frame-Erkennung)
- **Client-MAC-Adressen**

OUI-Lookup nutzt die interne `utils/oui_mini.py`-Datenbank zur Hersteller-Erkennung.

---

## Hashcat-Launcher

### Angriffsmodi

| Modus | hashcat | Beschreibung |
|-------|---------|--------------|
| **Dictionary** | `-a 0` | Wordlist direkt testen |
| **Dictionary + Rules** | `-a 0 -r best64.rule` | Wordlist + Mutationsregeln |
| **Bruteforce (Mask)** | `-a 3` | Maske z.B. `?d?d?d?d?d?d?d?d` (8 Ziffern) |
| **Combination** | `-a 1` | Zwei Wordlists kombinieren |

### Konfigurierbare Parameter

- **Wordlist** – Pfad zur Wordlist (z.B. `/Wordlists/rockyou.txt`)
- **Rules** – hashcat Rule-Datei (optional)
- **Device** – GPU-Auswahl (`-d`)
- **Workload** – Performance-Profil (`-w 1–4`)
- **Zusatz-Flags** – freie hashcat-Argumente

### Benchmark

Führt `hashcat -b -m 22000` aus und zeigt die Hash-Rate der verfügbaren GPUs/CPUs.

---

## Potfile-Viewer

Nach erfolgreichem Crack zeigt das Potfile die geknackten Passwörter:

```
<BSSID>:<SSID>:<Passwort>
```

Das Potfile liegt standardmäßig unter `hashcat.potfile` im hashcat-Verzeichnis. Der Viewer liest es live und filtert nach der aktuellen `.hc22000`-Datei.

---

## Typischer Workflow

```
1. PCAP laden  →  PCAP-Inspector prüft Handshake
2. Konvertieren → .hc22000 generieren
3. Hashcat starten:
   Modus: Dictionary
   Wordlist: rockyou.txt
   Rules: best64.rule
4. Potfile lesen → Passwort gefunden
```

---

## Voraussetzungen

- **tshark** – für PCAP-Konvertierung und Inspector
- **hashcat** – für das Cracking (GPU empfohlen)
- **PCAP mit vollständigem 4-Way-Handshake** – mindestens EAPOL-Frames 1+2 oder 2+3

---

## Hinweise

- WPA3-Handshakes werden in diesem Format nicht unterstützt
- Ohne GPU läuft hashcat deutlich langsamer (CPU-Fallback)
- `hcxdumptool` für Live-Capture ist nicht integriert; nutze Tab 4 (Handshake) oder Tab 5 (PMKID)
- rockyou.txt (14 Mio. Passwörter) ist ein guter Startpunkt; unter `C:\wordlists\` ablegen
