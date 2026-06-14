# Changelog

> Vollständiger, versionierter Verlauf auch als [CHANGELOG.md](https://github.com/G4MEOVER18/g4meover-security-suite/blob/main/CHANGELOG.md) im Repo. Releases: [GitHub Releases](https://github.com/G4MEOVER18/g4meover-security-suite/releases).

## v2.4.0 — Professionalisierung (Release)
- **Sicherheit**: `suite_config.json` wird nicht mehr in die `.exe` gebündelt (verhinderte API-Key-Leak); atomares, abgesichertes Config-Handling
- **Dokumentation**: MIT-`LICENSE`, überarbeitetes README, `CHANGELOG.md`, `requirements.txt`
- **Kontakt & Support**: E-Mail und Spenden-Optionen im About-Dialog und im Hilfe-Bereich
- Zentrale Projekt-Metadaten in `utils/meta.py` (Single Source of Truth)
- Erstes getaggtes Release (`v2.4.0`) mit eigenständiger `.exe` als Asset

## v2.4 — Tab-Konsolidierung & aktive Tests
- Module in **10 Kategorie-Tabs** gruppiert (verschachtelte Notebooks) für eine aufgeräumte
  Oberfläche
- **EDR-Detection-Tests**: reversible ATT&CK-Simulationen (AMSI, Run-Key, Scheduled Task, LSASS,
  Prozess-Spawn) mit Erkennungs-Prüfung
- **Passwort-Audit**: lokaler NTLM-Hash-Crack gegen Wordlist (secretsdump + hashcat)
- **Privesc**: aktive Beschreibbarkeits-Verifikation per Schreibtest
- **Konten**: neuer Tab „Abrufbare Passwörter" (Windows Credential Vault + WLAN-Schlüssel)
- **Secrets**: zeigt konkrete Fundstellen im Klartext statt nur Zähler

## v2.3 — Secrets, Konten, Firewall
- **Secrets-Audit**: Klartext-Geheimnisse aufspüren
- **Konten-Audit**: Policy + LSASS-/Credential-Schutz
- **Firewall-Audit**: Profile + eingehende Allow-Regeln

## v2.2 — Vuln-Scan
- **Vuln-Scan**: Patch-Status, bekannte Windows-CVEs (Indikator-Checks), NVD-Live-Abruf

## v2.1 — Privesc & AV/EDR
- **Privesc-Audit** (PowerUp/winPEAS-Stil)
- **AV/EDR-Funktionstest** (EICAR + Schutzschichten + ASR)
- **Reporting-Verdrahtung**: Audit-Befunde per Klick als Findings

## v2.0 — Defensive Säule
- neue read-only Defensive-Module: **Hardening**, **Exposure**, **Integrität**, **Event-Logs**
- zentraler `_ps_json`-Helfer (UTF-8-sichere PowerShell→JSON-Brücke)
- Umbenennung zur „Security Suite" (offensiv **und** defensiv)

## v1.5 und früher — Offensive Basis
- Phase 5: Live Capture, Wordlist-Manager, Isolation-Tester, VirusTotal, Masscan
- Reconnaissance (nmap/masscan), WiFi/WPA, Handshake, PMKID, Passwörter, Web-Testing, OSINT,
  Exploit-Research, Reporting
- UI-Overhaul mit Tab-Icons und Catppuccin-Mocha-Theme

---

Siehe auch: [[Home]] · [[Modul-Übersicht]]
