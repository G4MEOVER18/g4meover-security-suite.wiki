# Härtung — Defensive Audits

Die Härtungs-Kategorie ist das Herzstück der defensiven Seite. Alle Module sind **read-only**:
Sie bewerten die Sicherheitslage deines Systems und geben konkrete Empfehlungen, nehmen aber
**keine** Änderungen vor. Das Härten führst du anschließend bewusst selbst durch.

## Hardening — Windows-Baseline

Prüft das System gegen eine Härtungs-Baseline und vergibt einen **Ampel-Score**. Geprüft werden
u. a.:

- **BitLocker** (Systemlaufwerk verschlüsselt?)
- **Secure Boot** und **TPM**
- **Microsoft Defender**: Echtzeitschutz, Manipulationsschutz (Tamper Protection), Cloud-Schutz,
  ASR-Regeln, Signatur-Alter
- **Firewall-Profile** (Domain/Privat/Öffentlich)
- **UAC**, **SMBv1** (EternalBlue-Risiko), **LLMNR**, **RDP**
- lokale **Administratoren**, **Gast-Konto**
- **PowerShell-ScriptBlock-Logging**, ausstehender Neustart

Jeder Befund erhält einen Schweregrad (Kritisch/Hoch/Mittel/Niedrig/Info/OK) und eine
Empfehlung. Per **„Befunde an Reporting"** wandern sie in den Bericht.

## Konten

Audit von Konten, Passwort-Policy und Credential-Schutz — mit zwei Bereichen:

**Konten & Schutz**
- lokale Konten: aktiviert? Passwort erforderlich? Passwort-Ablauf? letzte Anmeldung
- eingebautes Administrator-/Gast-Konto
- Passwort-Policy (Mindestlänge, Komplexität, Historie, Lockout)
- **LSASS-/Credential-Schutz**: NoLMHash, **RunAsPPL** (LSASS als Protected Process),
  **WDigest** (Klartext-Credentials im Speicher?), NTLM-Kompatibilität, **Credential Guard**

**Abrufbare Passwörter**
- zeigt Zugangsdaten, die für deinen eigenen Benutzer im **Klartext** lesbar sind
  (Windows Credential Vault + gespeicherte WLAN-Schlüssel) — ein Awareness-Werkzeug, das
  verdeutlicht, was im Benutzerkontext angreifbar ist.

## Firewall

Read-only Audit der Windows-Firewall:
- pro Profil: aktiv? Default-Inbound-/Outbound-Aktion *(„NotConfigured" entspricht dem
  Windows-Standard „Block")*
- alle **eingehenden Allow-Regeln** mit Programm, Port, Profil und Remote-Adresse
- **nach außen exponierte** Regeln (Profil Öffentlich/Any + Remote Any) werden hervorgehoben

## AV / EDR

Funktionstest deiner Verteidigung — siehe Detailseite zu den [[Angriffstests#av--edr-funktionstest|EDR-Tests]]:
- **EICAR-Standardtest**: legt die harmlose EICAR-Testdatei an und prüft, ob Defender sie
  blockiert/entfernt
- **Schutzschichten**: Echtzeitschutz, Verhaltensüberwachung, Manipulationsschutz, Cloud, PUA,
  Netzwerkschutz, Controlled Folder Access
- **ASR-Regeln**: welche Attack-Surface-Reduction-Regeln aktiv sind und ob im Block- oder
  Audit-Modus

---

Siehe auch: [[Vuln-Scan]] · [[Angriffstests]] · [[Forensik]]
