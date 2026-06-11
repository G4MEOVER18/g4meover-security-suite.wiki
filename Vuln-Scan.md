# Vuln-Scan — Patch- & Schwachstellen-Check

Der Vuln-Scan beantwortet die Frage: **„Ist mein System gegen bekannte, schwere Windows-Lücken
gepatcht?"** Er arbeitet rein über read-only Indikatoren — es wird **kein** Exploit ausgeführt.

> **Hinweis zu „Zero-Days":** Echte, noch unbekannte Zero-Days kann kein Werkzeug erkennen. Dieser
> Scan prüft *bekannte* CVEs (die teils einmal Zero-Days waren) und deine Patch-Aktualität.

## Tab „Bekannte Schwachstellen"

Für jede Lücke wird ein Indikator geprüft und der Status „gepatcht / verwundbar" gemeldet — mit
CVE-ID und Empfehlung:

| CVE | Schwachstelle | Indikator |
|-----|---------------|-----------|
| CVE-2017-0144 | EternalBlue (MS17-010) | SMBv1 aktiviert? |
| CVE-2022-30190 | Follina (MSDT) | `ms-msdt`-Handler vorhanden? |
| CVE-2021-34527 | PrintNightmare | Spooler aktiv + Point-and-Print-Konfig |
| CVE-2021-36934 | HiveNightmare/SeriousSAM | SAM-Hive für Users lesbar? |
| CVE-2020-0796 | SMBGhost | SMBv3-Compression bei Build 1903/1909 |
| CVE-2019-0708 | BlueKeep | alter Build + RDP aktiv |
| CVE-2021-36942 | PetitPotam / WebDAV-Relay | WebClient-Dienst aktiv? |
| CVE-2021-26414 | DCOM-Hardening | Integritäts-Authentifizierung erzwungen? |

Befunde lassen sich gebündelt an das [[Reporting]] übergeben.

## Tab „Patch-Status"

- installierte Hotfixes (`Get-HotFix`)
- OS-Build und UBR
- Alter des letzten Updates (mit Bewertung)

## Tab „Aktuelle CVEs (NVD)"

Live-Abruf aktueller **kritischer** Microsoft/Windows-CVEs aus der NIST-NVD-Datenbank. So kannst du
abgleichen, ob dein Patch-Level neue Funde bereits abdeckt. Der Zeitraum ist einstellbar.

---

Siehe auch: [[Härtung]] · [[Angriffstests]]
