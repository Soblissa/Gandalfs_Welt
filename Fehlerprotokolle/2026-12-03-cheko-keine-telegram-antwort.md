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

## Ursache

Noch offen. Bekannte, bereits dokumentierte Altlasten sind ein isolierter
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
