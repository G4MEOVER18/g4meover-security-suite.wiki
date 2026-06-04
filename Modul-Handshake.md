# Modul: Handshake-Sniffer

**Tab 4** · Tool: `tshark`

---

## Übersicht

Der Handshake-Sniffer erfasst WPA/WPA2 4-Way-Handshakes live vom WLAN-Interface und speichert sie als PCAP für die spätere Analyse in Tab 3 (WiFi/WPA).

---

## Voraussetzungen

- **Wireshark/tshark** installiert (Pfad aus Einstellungen)
- WLAN-Adapter mit **Monitor-Mode-Unterstützung**
- Auf Windows: Npcap mit WinPcap-kompatiblem Modus installiert
- Bei manchen Adaptern: Treiber-spezifische Monitor-Mode-Aktivierung nötig

---

## Interface-Auswahl

Beim Öffnen des Tabs wird `tshark -D` ausgeführt. Der Interface-Name wird aus dem tshark-Pfad der Einstellungen bestimmt:

```
tshark -D
1. \Device\NPF_{GUID1}  (Intel Wi-Fi 6)
2. \Device\NPF_{GUID2}  (Realtek USB WLAN)
3. \Device\NPF_Loopback
```

**Wichtig:** Der richtige Interface-Name muss aus der tshark-Ausgabe kommen, nicht aus dem Windows-Netzwerk-Manager. Die Suite extrahiert ihn automatisch aus dem Format `1. \Device\NPF_{...} (Beschreibung)`.

---

## Handshake-Capture

```bash
tshark -i <interface> \
  -Y "eapol" \
  -w handshake.pcap
```

Die Suite filtert live auf EAPOL-Frames und zeigt erkannte Handshakes in Echtzeit.

**EAPOL-Frame-Erkennung:**
- Frame 1: ANonce vom AP
- Frame 2: SNonce + MIC vom Client
- Frame 3: GTK-Install vom AP
- Frame 4: ACK vom Client

Ein vollständiger 4-Way-Handshake benötigt mindestens Frames 1+2 oder 2+3 für hashcat.

---

## PCAP speichern

Die erfasste PCAP wird im Workspace gespeichert:
```
C:\Users\...\pentest\handshake_<SSID>_<timestamp>.pcap
```

Diese Datei kann direkt in Tab 3 (WiFi/WPA) geladen und konvertiert werden.

---

## Handshake-Analyse

Nach dem Capture zeigt die Analyse:
- Erkannte SSIDs (Netzwerknamen)
- BSSIDs (AP-MAC-Adressen) mit OUI-Lookup
- Client-MAC-Adressen
- Anzahl EAPOL-Frames
- Ob ein vollständiger Handshake vorhanden ist

---

## Hinweise

- Auf Windows ist Monitor-Mode schwierig – dedizierter USB-WLAN-Adapter empfohlen (z.B. Alfa AWUS036ACH)
- Handshake kann nur erfasst werden, wenn ein Client sich **während** der Erfassung mit dem AP verbindet oder per Deauth-Angriff getrennt und neu verbunden wird
- Deauthentication-Angriffe (IEEE 802.11 Deauth-Frames) sind in der Suite nicht direkt implementiert – hierfür `aireplay-ng` oder `mdk4` extern verwenden
