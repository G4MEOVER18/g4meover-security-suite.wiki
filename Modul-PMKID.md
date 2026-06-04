# Modul: PMKID-Capture

**Tab 5** · Tool: `tshark`

---

## Übersicht

PMKID-basiertes Cracking ist eine modernere Alternative zum klassischen Handshake-Angriff. Es wird **kein verbundener Client** benötigt – der PMKID kann direkt vom Access Point abgefangen werden.

---

## Was ist PMKID?

Der PMKID (Pairwise Master Key Identifier) ist ein Hash, der im ersten EAPOL-Frame (RSN-IE) enthalten ist und vom AP gesendet wird:

```
PMKID = HMAC-SHA1-128(PMK, "PMK Name" || AP_MAC || STA_MAC)
```

Da der PMK aus dem WLAN-Passwort abgeleitet wird, kann der PMKID ohne vollständigen Handshake direkt mit hashcat gecrackt werden (Mode `-m 22000` oder `-m 16800`).

---

## Voraussetzungen

- tshark mit Npcap
- WLAN-Adapter (Monitor-Mode empfohlen, aber nicht zwingend für alle APs)
- Ziel-AP muss WPA2-Personal (PSK) nutzen

---

## Capture-Vorgang

```bash
tshark -i <interface> \
  -Y "eapol.keydes.key_info == 0x0089 and wlan.fc.type_subtype == 0" \
  -w pmkid.pcap
```

Die Suite zeigt erkannte PMKIDs in Echtzeit mit:
- BSSID des Access Points
- SSID (falls im Beacon sichtbar)
- PMKID-Wert (Hex)

---

## Conversion zu hashcat-Format

PMKID-Format für hashcat (`-m 22000`):
```
<PMKID>*<BSSID ohne Doppelpunkt>*<Client-MAC>*<SSID hex>
```

Die Suite konvertiert automatisch nach der Erfassung.

---

## Cracking

Die erzeugte `.hc22000`-Datei kann direkt in Tab 3 (WiFi/WPA) geladen und mit hashcat gecrackt werden:

```bash
hashcat -m 22000 pmkid.hc22000 rockyou.txt
```

---

## Unterschied: PMKID vs. Handshake

| | PMKID | Handshake |
|---|-------|----------|
| Client nötig | Nein | Ja |
| Frames nötig | 1 (erster EAPOL) | 4 (vollständiger Handshake) |
| hashcat-Mode | 22000 / 16800 | 22000 |
| Kompatibilität | WPA2-Personal | WPA/WPA2 |
| Erfolgsrate | Hängt vom AP ab | Hoch bei verbundenem Client |

---

## Hinweise

- Nicht alle APs senden PMKID; ältere Router oft nicht
- WPA3 verwendet SAE, das nicht anfällig für PMKID-Angriffe ist
- Für höchste Erfolgsrate: Kombination aus PMKID-Versuch (passiv) und Handshake-Capture (Tab 4)
