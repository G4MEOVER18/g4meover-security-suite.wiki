# Modul-Übersicht

Die Suite gliedert ihre 27 Module in **10 Kategorie-Tabs**. Verwandte Werkzeuge liegen als
Unter-Tabs in einem gemeinsamen Bereich, sodass die oberste Tableiste übersichtlich bleibt.

## Dashboard
Zentrale Startseite: Tool-Status-Grid, Aktivitäts-Log und Quickstart-Buttons, die direkt in die
passenden Module springen.

## Recon — Aufklärung *(offensiv)* → [[Recon]]
| Modul | Funktion |
|-------|----------|
| Netzwerk | nmap (8 Profile) + Masscan, Treeview, Export, History |
| OSINT | WhoIs, DNS, Geo-IP, crt.sh-Subdomains, Shodan, OUI/BSSID |
| Web-Testing | gobuster/feroxbuster, nikto, sqlmap, Tech-Fingerprint |
| Exploits | searchsploit, NIST-NVD-CVE-Suche, Metasploit-Quickstart |
| Live Capture | tshark-Live-Mitschnitt, BPF-Filter, PCAP speichern |

## WLAN *(offensiv)* → [[WLAN]]
| Modul | Funktion |
|-------|----------|
| WiFi / WPA | PCAP→hc22000, Inspector, Hashcat-Launcher, Benchmark |
| Handshake | Handshake-Capture und -Analyse |
| PMKID | PMKID-Capture |
| Isolation | Netzwerk-Segment-Isolationstest, gefährliche Ports + CVE-Bezug |

## Passwörter → [[Passwörter]]
| Modul | Funktion |
|-------|----------|
| Passwörter | hashcat + john + hydra, Hash-Identifikation, VirusTotal-Lookup |
| Wordlists | Wordlist-Manager: dedup, sortieren, Regeln, Crunch |
| Secrets | Klartext-Geheimnisse auf dem eigenen System aufspüren *(read-only)* |

## Härtung — Defensive Audits *(read-only)* → [[Härtung]]
| Modul | Funktion |
|-------|----------|
| Hardening | Windows-Baseline-Check mit Ampel-Score |
| Konten | Konten-, Passwort-Policy- & Credential-Schutz, abrufbare Passwörter |
| Firewall | Profile + eingehende Allow-Regeln, exponierte Dienste |
| AV / EDR | EICAR-Funktionstest, Schutzschichten- & ASR-Status |

## Angriffstests *(read-only Audits + reversible Tests)* → [[Angriffstests]]
| Modul | Funktion |
|-------|----------|
| Privesc | Lokale Privilege-Escalation-Vektoren + aktive Verifikation |
| Exposure | Lauschende Dienste + Prozess + Signatur, nmap-Self-Scan |
| Vuln-Scan | Patch-Status + bekannte Windows-CVEs + NVD-Live → [[Vuln-Scan]] |
| EDR-Tests | Reversible ATT&CK-Simulationen, Detection-Prüfung |
| Passwort-Audit | Lokaler NTLM-Hash-Crack gegen Wordlist |

## Forensik / Monitoring *(read-only)* → [[Forensik]]
| Modul | Funktion |
|-------|----------|
| Integrität | Persistence-Audit (Autostart) + File-Integrity (SHA256) |
| Event-Logs | Sicherheitsrelevante Windows-Events analysieren |

## Auswertung & System
| Modul | Funktion |
|-------|----------|
| Reporting | Findings-Manager, Timeline, Report-Generator → [[Reporting]] |
| Einstellungen | Tool-Pfade, API-Keys, Workspace, Proxy → [[Konfiguration]] |
| Hilfe | Schritt-für-Schritt-Anleitungen und Workflow |

---

**Read-only-Prinzip:** Sämtliche Defensive- und Audit-Module *zeigen* Schwachstellen nur auf —
sie verändern das System nicht. Die einzigen Ausnahmen sind klar gekennzeichnete, **reversible**
Tests (EDR-Simulationen, Privesc-Verifikation), die ihre Aktionen sofort wieder rückgängig machen.
