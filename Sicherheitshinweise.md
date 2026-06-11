# Sicherheitshinweise

Die G4MEOVER Security Suite ist ein mächtiges Werkzeug. Mit dieser Macht geht Verantwortung einher.

## Rechtlicher Rahmen

> **Nur für autorisierte Sicherheitstests, CTF-Challenges und Bildung.**

- Setze die offensiven Module (Netzwerk-Scans, Web-Tests, WLAN-Capture, Passwort-Cracking,
  Exploit-Recherche) **ausschließlich** gegen Systeme und Netze ein, für die du eine
  **ausdrückliche, nachweisbare Erlaubnis** besitzt — typischerweise dein eigenes Eigentum, eine
  beauftragte Pentest-Engagement oder eine CTF-Umgebung.
- Das unbefugte Scannen, Eindringen oder Abhören fremder Systeme/Netze ist in den meisten
  Rechtsordnungen **strafbar** — auch ohne Schaden.
- Die defensiven Module sind auf das **eigene** System ausgelegt (Selbst-Assessment, Härtung).

## Verantwortungsvoller Einsatz der Test-Module

- **Read-only-Audits** (Hardening, Konten, Firewall, Vuln-Scan, Secrets, Privesc-Audit, Exposure,
  Integrität, Event-Logs) verändern das System nicht.
- **Reversible Tests** (EDR-Detection-Tests, Privesc-Verifikation, EICAR) führen harmlose Aktionen
  aus und räumen sie sofort wieder auf. Führe sie dennoch bewusst und nur am eigenen System aus.
- Der **Passwort-Audit** extrahiert lokale Hashes (Adminrechte) und löscht die Hive-Sicherungen
  danach wieder. Behandle die Ausgaben (geknackte Passwörter) vertraulich.

## Umgang mit gefundenen Geheimnissen

Das **Secrets**-Modul und der **Konten**-Tab zeigen Zugangsdaten teils im Klartext an. Diese Daten
sind sensibel:
- nicht in Screenshots/Reports weitergeben, die das Haus verlassen
- die aufgezeigten Schwachstellen (Klartext-Passwörter, schwache Konfigurationen) anschließend
  beheben

## EICAR und Defender-Ausnahmen

- Die **EICAR-Testdatei** ist kein Schadcode, sondern der von der Antiviren-Industrie definierte
  Standard-Funktionstest. Defender wird darauf reagieren — das ist beabsichtigt.
- **Defender-Ausnahmen** schwächen den Schutz. Setze sie nur auf einem dedizierten Testsystem und
  so eng wie möglich. Manipulationsschutz nach dem Setzen wieder aktivieren.

## Haftungsausschluss

Die Nutzung erfolgt auf eigene Verantwortung. Der Autor übernimmt keine Haftung für Schäden oder
für einen missbräuchlichen Einsatz der Software.

---

Siehe auch: [[Installation]] · [[Konfiguration]]
