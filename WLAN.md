# WLAN

Werkzeuge rund um WLAN-Sicherheit: WPA-Handshake-Verarbeitung, Capture, PMKID und ein
Segment-Isolationstest. Gedacht für die Prüfung **eigener** Funknetze.

> ⚠️ Das Mitschneiden und Angreifen fremder Funknetze ist illegal. Nutze diese Module nur für
> deine eigenen Netze oder mit ausdrücklicher Genehmigung.

## WiFi / WPA

End-to-End-Verarbeitung von WPA-Material:
- **PCAP → hc22000**: konvertiert Mitschnitte ins hashcat-Format (Modus 22000)
- **Inspector** mit OUI-Auflösung — zeigt erfasste APs/Clients
- **Hashcat-Launcher** mit Potfile-Verwaltung
- **Benchmark** der Cracking-Leistung

## Handshake

Erfassung und Analyse von WPA-4-Way-Handshakes. Prüft die Vollständigkeit eines Handshakes und
bereitet ihn für das Cracking auf.

## PMKID

Capture des **PMKID**-Werts (clientless attack) aus dem ersten EAPOL-Frame — geeignet für APs,
die PMKID preisgeben, ohne dass ein Client verbunden sein muss.

## Isolation

Prüft die **Netzwerk-Segmentierung**: Testet per TCP-Connect oder Ping, ob Segmente, die getrennt
sein sollten, tatsächlich isoliert sind. Ein schneller Port-Scan deckt 24 bekannte gefährliche
Ports ab und verknüpft sie mit **CVE-Referenzen**. Nützlich, um zu verifizieren, dass z. B. das
Gäste-WLAN nicht auf interne Dienste zugreifen kann.

---

Siehe auch: [[Recon]] · [[Passwörter]]
