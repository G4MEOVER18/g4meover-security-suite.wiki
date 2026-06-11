# FAQ — Häufige Fragen

**Brauche ich Administratorrechte?**
Für die offensiven Module meist nicht. Viele Defensive-Audits liefern als Administrator jedoch
vollständigere Ergebnisse (z. B. BitLocker-Status, Security-Event-Log, SAM-Zugriff, Passwort-Audit).
Die Suite läuft auch ohne Adminrechte und kennzeichnet, wo etwas nicht ausgelesen werden konnte.

**Ein Tool wird nicht erkannt — was tun?**
Den Pfad in den [[Konfiguration|Einstellungen]] manuell hinterlegen und die Tool-Erkennung neu
anstoßen. Module ohne ihr Werkzeug bleiben nutzbar, weisen aber auf das fehlende Tool hin.

**Defender blockiert die Suite oder einzelne Tools.**
Das ist bei echten Sicherheitswerkzeugen normal. Auf einem eigenen Testsystem kannst du mit
`installer/add_defender_exclusions.ps1` Ausnahmen setzen (Adminrechte; Manipulationsschutz ggf.
kurz deaktivieren). Siehe [[Sicherheitshinweise]].

**Verändern die Defensive-Module mein System?**
Nein. Alle Audits sind read-only. Die einzigen Ausnahmen sind klar gekennzeichnete, reversible
Tests (EDR-Simulationen, Privesc-Verifikation, EICAR), die ihre Aktionen sofort wieder rückgängig
machen.

**Erkennt der Vuln-Scan echte Zero-Days?**
Nein — unbekannte Zero-Days kann kein Werkzeug erkennen. Der Scan prüft *bekannte* CVEs und deine
Patch-Aktualität. Siehe [[Vuln-Scan]].

**Der EICAR-Test schlägt Alarm — ist das schlimm?**
Im Gegenteil: Das bedeutet, dein Virenschutz funktioniert. EICAR ist eine harmlose Standard-
Testdatei. Reagiert Defender **nicht**, solltest du Echtzeitschutz/Ausnahmen prüfen.

**Wo werden Ergebnisse gespeichert?**
Im Workspace-Verzeichnis (in den Einstellungen konfigurierbar): Scan-Exporte, PCAPs,
FIM-Baselines und generierte Reports.

**Wie übernehme ich Audit-Befunde in einen Bericht?**
Jedes Audit-Modul hat einen Button „An Reporting". Die Befunde erscheinen dann im
[[Reporting]]-Tab und können als Markdown/HTML/TXT exportiert werden.

**Läuft die Suite auch unter Linux/macOS?**
Die Defensive-Module sind stark auf Windows (PowerShell, Defender, Event-Log, Registry) ausgelegt.
Die offensiven Module sind portabler, die Suite ist aber primär für Windows konzipiert.

---

Siehe auch: [[Installation]] · [[Sicherheitshinweise]] · [[Changelog]]
