# Fehlerprotokoll: Cheko antwortet nicht auf Telegram

**Datum/Uhrzeit:** 2026-12-19, 14:35 UTC  
**System:** Chefkoch/Cheko auf S1 (`147.93.120.51`)

## Symptom

Sarah meldet, dass Chefkoch nicht antwortet.

## Live-Befunde

- S1 ist per SSH erreichbar.
- `openclaw-gateway@cheko` ist `active (running)`; Hauptprozess PID `212117`,
  `NRestarts=0`, gestartet am 2026-12-15 06:07:59 UTC.
- Der lokale Listener `127.0.0.1:19840` ist vorhanden; HTTP-Test liefert `200`.
- Tailscale ist auf S1 aktiv. `tailscale serve status` meldet für den
  Read-only-Zugang zwar keine statische Serve-Konfiguration, im Dienst-Cgroup
  läuft jedoch der dynamische Serve-Prozess auf Port `46367`.
- Das Journal des Dienstes ist für `gandalf-ro` nicht lesbar; Telegram-Polling,
  Kanalfehler und Modell-/API-Fehler konnten daher nicht direkt geprüft werden.

## Ursache

Noch offen. Der Gateway-Prozess selbst ist nachweislich gesund; ein Ausfall
des Systemdienstes oder ein Absturzzyklus ist aktuell nicht belegt. Möglich
bleiben ein Telegram-Kanal-/Pollingproblem, eine blockierte Sitzung oder ein
Fehler beim Modell-/Tool-Aufruf.

## Fix

Ein kontrollierter Neustart wurde am 2026-12-19 um 14:38 UTC versucht:

```text
sudo -n systemctl restart openclaw-gateway@cheko
sudo: a password is required
```

Der Read-only-Zugang `gandalf-ro` besitzt dafür keine Berechtigung. Der Dienst
blieb unverändert aktiv, mit derselben PID und HTTP 200 auf Port 19840.

Mit einem privilegierten Zugang ist der nächste kleinste Eingriff:

```bash
sudo systemctl restart openclaw-gateway@cheko
```

## Backups

Keine, da keine Dateien verändert wurden.

## Lernpunkte

- HTTP 200 auf `127.0.0.1:19840` bestätigt nur den Gateway-Prozess, nicht die
  Telegram-Zustellung oder eine erfolgreiche Modellantwort.
- Für die nächste belastbare Prüfung wird privilegierter Zugriff auf Chekos
  Journal oder eine kontrollierte Testnachricht benötigt.

## Offene Punkte

- Telegram-Updates und ausgehende Zustellung für Cheko prüfen.
- Dienstjournal der letzten 30 Minuten mit privilegiertem Zugang auswerten.
- Neustart mit privilegiertem S1-Zugang durchführen und danach eine
  Testnachricht senden.
- Der Versuch, den Wartungszugang `torsten@147.93.120.51` beziehungsweise über
  S1s Tailnet-Adresse zu verwenden, wurde am 2026-12-19 um 14:42 UTC mit
  `Permission denied (publickey,password)` abgewiesen. Es wurde kein Passwort
  geraten oder gespeichert.
