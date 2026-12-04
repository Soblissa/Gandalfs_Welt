# Fehlerprotokoll: Cheko antwortet nicht auf Telegram

**Datum/Uhrzeit:** 2026-12-03, 17:26 UTC  
**System:** Cheko / Chefkoch auf S1 (`147.93.120.51`, `openclaw-gateway@cheko`)

## Symptom

Sarah meldet, dass der ILA-Agent Cheko beziehungsweise der Telegram-Bot
`@ila_chefkoch_bot` nicht reagiert.

## Bisherige Befunde

- S1 ist per SSH-Netzwerk erreichbar.
- Der öffentliche Gateway-Port `19840` ist von hier aus nicht erreichbar;
  das passt grundsätzlich zur dokumentierten Bindung an `127.0.0.1:19840`.
- Der administrative SSH-Zugang für `gandalf` wird sowohl über die öffentliche
  Adresse als auch über die Tailscale-Adresse abgewiesen. Der Zustand von
  `openclaw-gateway@cheko`, Telegram-Polling und Journal konnte daher nicht
  live verifiziert werden.
- Korrektur nach Prüfung am 2026-12-04 um 07:15 UTC: Der Read-only-Zugang als
  `gandalf-ro` funktioniert. `openclaw-gateway@cheko` ist systemd-seitig zwar
  `active`, hatte aber `NRestarts=128`; wegen `Restart=always` liegt damit ein
  Absturz-/Neustartzyklus vor. Es lauschte weder auf `19840` noch auf dem
  Unit-Default `18789`; lokaler HTTP-Test auf `19840` scheiterte. Das Cheko-
  Journal ist für `gandalf-ro` nicht lesbar.
- 07:20 UTC: Mit dem vorhandenen `gandalfadmin`-Zugang wurde bestätigt, dass
  `/etc/openclaw/users/cheko.env` Port `19840` setzt und Chekos Konfiguration
  `bind: loopback` plus `tailscale.mode: serve` verwendet. Ursache des
  ursprünglichen Absturzes war fehlende Tailscale-Operatorberechtigung für
  `cheko`; OpenClaw brach beim Aufruf von `sudo -n tailscale serve status`
  ab. Vor der Korrektur wurde `/home/cheko/.openclaw/openclaw.json` nach
  `/root/cheko-openclaw.json.before-tailscale-fix-20261204T072123Z` gesichert.
- 07:21 UTC: `tailscale set --operator=cheko` ausgeführt und Gateway neu
  gestartet. Danach stabil: `NRestarts=0`, Listener `127.0.0.1:19840`, HTTP
  `200`, Tailscale-Serve aktiv. Der Telegram-Kanal wurde anschließend gezielt
  über Port `19840` gestartet; Polling empfing Updates und eine Nachricht an
  Chat `6794537024` wurde erfolgreich zugestellt. Ein zwischenzeitlicher
  SQLite-Integritätsfehler trat einmalig während des Neustarts auf und ist
  bislang nicht erneut aufgetreten.

## Ursache

Behoben: fehlende Tailscale-Operatorberechtigung bei aktiviertem Tailscale-
Serve. Bekannte, nicht blockierende Altlasten bleiben der `/dashboard`-
Befehlskonflikt; die SQLite-Integritätsprüfung sollte weiter beobachtet werden.
Heartbeat-Fehler sowie ein nicht blockierender `/dashboard`-Befehlskonflikt.

## Fix / Backups

Noch kein Eingriff; keine Backups erforderlich.

## Nächster Schritt

Mit privilegiertem Zugang auf S1 prüfen:

```bash
systemctl is-active openclaw-gateway@cheko
journalctl -u openclaw-gateway@cheko --since '30 minutes ago' --no-pager -o short-iso
```

Danach Telegram-Verbindung und gegebenenfalls Auth-/Modellfehler prüfen.

## Lernpunkte / offene Punkte

- Ein nicht erreichbarer Port `19840` beweist keinen Ausfall, da der Dienst
  absichtlich lokal gebunden ist.
- Für eine belastbare Diagnose fehlt weiterhin der Wartungszugang zu S1.
