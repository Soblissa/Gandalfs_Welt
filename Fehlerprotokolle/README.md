# Fehlerprotokolle

Zentrale Ablage fuer dokumentierte Stoerungen an Sarahs und dtos Infrastruktur.

## Zweck
- Jede nennenswerte Stoerung an Servern, Gateways, Agenten oder Diensten wird hier festgehalten.
- Ziel: bei einem erneuten Vorfall zuerst hier nachsehen, ob wir das Muster schon kennen. Kein Fehler soll zweimal aus dem Nichts diagnostiziert werden muessen.

## Regel (verbindlich, Sarah, 2026-07-30)
- Gandalf schaut bei jedem neuen Vorfall **zuerst** in diesem Ordner nach, bevor er ins Blaue diagnostiziert.
- Neue Vorfaelle werden hier abgelegt, nicht mehr in `wissensdatenbank/wartung/`.
- Ausnahme: geplante Wartung (Routine) bleibt weiterhin in `wissensdatenbank/wartung/`.

## Namenskonvention
- Dateiname: `YYYY-MM-DD-<system>-<kurzbeschreibung>.md`
- Beispiel: `2026-07-30-chefkoch-config-und-key.md`

## Was gehoert in jeden Eintrag
1. **Datum, Uhrzeit (UTC), betroffenes System**
2. **Symptom** wie es sich fuer den Nutzer gezeigt hat.
3. **Ursache(n)** klar getrennt aufgezaehlt, wenn es mehrere Schichten gab.
4. **Fix** mit konkreten Kommandos oder Dateipfaden.
5. **Backups** die vor dem Eingriff angelegt wurden.
6. **Lernpunkte** und Merkregeln fuer den naechsten Vorfall.
7. **Offene Punkte** die nach dem Fix noch zu klaeren sind.

## Index

| 2026-12-19 | Cheko (S1) | Gateway gesund, Chefkoch antwortet laut Sarah dennoch nicht; Telegram-/Modellpfad mangels Journalrechten noch ungeprüft | [2026-12-19-cheko-keine-telegram-antwort.md](2026-12-19-cheko-keine-telegram-antwort.md) |
| Datum | System | Titel | Datei |
| 2026-12-14 | Turiya (S3) | JSON-Konfiguration durch Escaping-Fehler kurzzeitig ungültig; aus Sicherung wiederhergestellt und Telegram-ID freigeschaltet | [2026-12-14-s3-turiya-config-escapefehlers.md](2026-12-14-s3-turiya-config-escapefehlers.md) |
| 2026-12-13 | Cheko (S1) | Semantische Suche wird fälschlich als deaktiviert gemeldet; Live-Index vollständig und aktiv | [2026-12-13-cheko-semantische-suche-falsch-als-deaktiviert-gemeldet.md](2026-12-13-cheko-semantische-suche-falsch-als-deaktiviert-gemeldet.md) |
|---|---|---|---|
| 2026-12-03 | Cheko (S1) | Telegram-Bot reagiert laut Sarah nicht; Live-Prüfung durch fehlenden SSH-Zugang blockiert | [2026-12-03-cheko-keine-telegram-antwort.md](2026-12-03-cheko-keine-telegram-antwort.md) |
| 2026-11-18 | S1 / Chantall und user2 | OpenAI-Embeddings wegen fehlendem Guthaben bzw. ungültigem Schlüssel ausgefallen; auf lokales Ollama/`nomic-embed-text` umgestellt | [2026-11-18-s1-embedding-openai-ausgefallen.md](2026-11-18-s1-embedding-openai-ausgefallen.md) |
| 2026-11-09 | S1–S4 / Gandalf | SSH-Zugang auf S1/S2 abgewiesen, S4-Hostschlüssel geändert; S3 sudo und Update-Automatik geprüft | [2026-11-09-gandalf-ssh-auth-und-update-status.md](2026-11-09-gandalf-ssh-auth-und-update-status.md) |
| 2026-10-28 | Chefkoch (Server 1, `cheko`) | Telegram-Secret, Gateway-Authentifizierung und DM-Sitzungstrennung offen; Live-Reparatur durch fehlenden Wartungszugang blockiert | [2026-10-28-chefkoch-sicherheitskonfiguration.md](2026-10-28-chefkoch-sicherheitskonfiguration.md) |
| 2026-10-11 | SS1 (`srv1492182`) | `gandalfadmin` besitzt unerwuenschtes passwortloses sudo | [2026-10-11-ss1-gandalfadmin-passwortloses-sudo.md](2026-10-11-ss1-gandalfadmin-passwortloses-sudo.md) |
| 2026-10-06 | Konfuzius (S3) | Memory-Index ohne Metadaten; fehlender Embedding-Provider auf lokales Ollama umgestellt | [2026-10-06-konfuzius-memory-index-metadaten-fehlen.md](2026-10-06-konfuzius-memory-index-metadaten-fehlen.md) |
| 2026-10-04 | Konfuzius (S3) | `web_search` ohne Provider; vorhandener OpenRouter-Zugang kann Perplexity Search versorgen | [2026-10-04-konfuzius-websuche-ohne-provider.md](2026-10-04-konfuzius-websuche-ohne-provider.md) |
| 2026-09-19 | S4 (167.235.129.145) | SSH-Hostschlüssel weicht vom bekannten Schlüssel ab; Ursache ungeklärt | [2026-09-19-s4-ssh-hostschluessel-geaendert.md](2026-09-19-s4-ssh-hostschluessel-geaendert.md) |
| 2026-09-15 | Gandalf / lokaler Workspace | Collabora-Vorlagen zunächst aus falschem Arbeitsverzeichnis geprüft | [2026-09-15-gandalf-vorlagen-verifikation-relativpfad.md](2026-09-15-gandalf-vorlagen-verifikation-relativpfad.md) |
| 2026-09-13 | Cheko (Server 1) | `doctor --fix` scheitert an extern verwalteter Gateway-System-Unit | [2026-09-13-cheko-doctor-service-ownership.md](2026-09-13-cheko-doctor-service-ownership.md) |
| 2026-09-13 | Cheko (Server 1) | Telegram-Befehl `/dashboard` nach Update doppelt registriert; Gateway bleibt aktiv | [2026-09-13-cheko-telegram-dashboard-befehlskonflikt.md](2026-09-13-cheko-telegram-dashboard-befehlskonflikt.md) |
| 2026-09-12 | Chefkoch (Server 1, `cheko`) | 129,07 USD ohne bewusste Nutzung; vollständig Claude Opus 5 zugeordnet, verursachender Key/Prozess noch offen | [2026-09-12-chefkoch-unerklaerte-anthropic-kosten.md](2026-09-12-chefkoch-unerklaerte-anthropic-kosten.md) |
| 2026-09-09 | Server 1 (`srv1492182`), OpenClaw-Agent | Anthropic-Guthaben leer; alle Fallbacks teilen dasselbe gesperrte Auth-Profil | [2026-09-09-s1-anthropic-guthaben-und-fallback.md](2026-09-09-s1-anthropic-guthaben-und-fallback.md) |
| 2026-09-09 | Chefkoch (Server 1, `cheko`) | Isolierter Heartbeat scheitert stuendlich trotz gesundem und neu gestartetem Gateway; Detailursache mangels Journal-Recht noch offen | [2026-09-09-chefkoch-heartbeat-fehlgeschlagen.md](2026-09-09-chefkoch-heartbeat-fehlgeschlagen.md) |
| 2026-07-30 | Chefkoch (Server 1, `user1`) | Konfig-Schema, Prozess-Doppelung, alter Anthropic-Key an mehreren Stellen, Session-Model-Override auf `o3-mini` | [2026-07-30-chefkoch-config-und-key.md](2026-07-30-chefkoch-config-und-key.md) |
| 2026-08-16 | Gandalf (Server 3), Wochenbericht-Timer und OpenClaw-Gateway | Wochenbericht-Skript schickte nur den Prompt statt des Berichts; zusaetzlich leakte ein Tool-Fehler an Sarahs Chat | [2026-08-16-wochenbericht-timer-und-tool-error-leak.md](2026-08-16-wochenbericht-timer-und-tool-error-leak.md) |
| 2026-08-29 | Gandalf (Server 3), Wochentrigger | KI- und Modellvergleichstimer versandten nur Arbeitsauftraege; Samstag-Wrapper verlor seine Message | [2026-08-29-gandalf-wochentrigger-nur-arbeitsauftrag.md](2026-08-29-gandalf-wochentrigger-nur-arbeitsauftrag.md) |
| 2026-08-29 | Gandalf, lokaler botrepo-Workspace | Ansible-Syntaxpruefung nicht verfuegbar; YAML-Ersatzpruefung erfolgreich | [2026-08-29-gandalf-ansible-pruefprogramm-fehlt.md](2026-08-29-gandalf-ansible-pruefprogramm-fehlt.md) |
| 2026-08-29 | botrepo, Branch GandalfsWebadministration | Rebase-Konflikt zwischen neuer nextctl-info- und website-Schnittstelle | [2026-08-29-botrepo-automagia-rebase-konflikt.md](2026-08-29-botrepo-automagia-rebase-konflikt.md) |
| 2026-08-29 | automagia.org auf SS2 | Startseitenbild wurde wegen unvollstaendiger Caddy-Route mit HTTP 404 beantwortet | [2026-08-29-automagia-startseitenbild-404.md](2026-08-29-automagia-startseitenbild-404.md) |
| 2026-08-29 | Gandalf-Controlhost / botrepo | Deploy-Aufruf vermischte nextctl- und magiactl-Befehlsebene | [2026-08-29-automagia-falsche-cli-ebene.md](2026-08-29-automagia-falsche-cli-ebene.md) |
| 2026-09-02 | Gandalf / OpenClaw-Websuche | Perplexity-Key im Gateway-Prozess nicht verfuegbar | [2026-09-02-gandalf-perplexity-key-fehlt.md](2026-09-02-gandalf-perplexity-key-fehlt.md) |
| 2026-09-05 | Gandalf (Server 3) | Aktivierte, derzeit gescheiterte Monero-Miner-Unit und offene INPUT-Policy bei öffentlichen VNC-Ports | [2026-09-05-s3-miner-unit-und-offene-host-firewall.md](2026-09-05-s3-miner-unit-und-offene-host-firewall.md) |
| 2026-09-06 | Gandalf (Server 3) | Kompromittierung: Root-Downloader `ssshd` überlastete SSH und zentrale Systemdienste; Persistenz weiterhin aktiv | [2026-09-06-s3-kompromittierung-ssshd.md](2026-09-06-s3-kompromittierung-ssshd.md) |
| 2026-09-09 | Gandalf / OpenClaw-Gateway | Websuche ohne API-Key; Browser-Control mit WebSocket 1006 nicht erreichbar | [2026-09-09-gandalf-webrecherche-werkzeuge.md](2026-09-09-gandalf-webrecherche-werkzeuge.md) |
