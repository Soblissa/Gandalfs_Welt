# S3 / Turiya: JSON-Konfiguration durch Escaping-Fehler kurzzeitig ungueltig

- **Datum/Uhrzeit (UTC):** 2026-12-14, 08:17–08:18
- **System:** S3 (`187.124.191.206`), Turiya, `/home/turyia/.openclaw/openclaw.json`
- **Symptom:** Der erste Änderungsversuch zur Aufnahme der Telegram-ID `9274068003` scheiterte, weil `jq` auf S3 nicht installiert ist. Der anschließende Node-Ersatz schrieb durch fehlerhaftes Shell-Escaping ein wörtliches `\\n` hinter das JSON-Dokument.
- **Ursache(n):** Fehlendes `jq`; zusätzlich ein Escaping-Fehler beim Schreiben des abschließenden Zeilenumbruchs.
- **Fix:** Die unmittelbar vor dem Eingriff erzeugte Sicherung `openclaw.json.bak.20261214T081744Z` wiederhergestellt. Danach die Allowlist mit Node sauber ergänzt, JSON erneut geparst und `openclaw-gateway@turyia` neu gestartet.
- **Backups:** `/home/turyia/.openclaw/openclaw.json.bak.20261214T081744Z`; keine Geheimnisse dokumentiert.
- **Lernpunkte:** Vor einem Konfigurationsschreibvorgang muss der Parser lokal verfügbar sein; bei Shell-Escaping keine literal-String-Newline erzeugen. Nach jeder Änderung JSON parsen und den Dienststatus samt Restart-Counter prüfen.
- **Offene Punkte:** Keine; Turiya ist aktiv, `NRestarts=0`, und die neue ID steht in Telegram- sowie Owner-Allowlist.
