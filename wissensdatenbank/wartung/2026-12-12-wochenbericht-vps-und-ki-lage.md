# Wochenbericht VPS und KI-Lage – 12. Dezember 2026

Prüfzeit: 12.12.2026, 06:05–06:06 UTC. S1 ausschließlich per SSH als `gandalf-ro`, S3 lokal und lesend. Für S2 und S4 besteht kein Read-only-Zugang; dort wurden nur ICMP und ausgewählte TCP-Ports geprüft.

## Fakten – VPS

| VPS | Erreichbarkeit und Ressourcen | Dienste und Logs | Updates | Sicherheitslage |
|---|---|---|---|---|
| S1 `147.93.120.51` | ICMP 0 % Verlust, Ø 2,0 ms; SSH als `gandalf-ro`; Load 0,03/0,06/0,02; RAM 3,1/15 GiB; `/` 37/193 GB (20 %), Inodes 4 % | SSH, Docker, Tailscale, unattended-upgrades und die Gateways Chantall/Cheko/user2 aktiv. `lightdm` fehlgeschlagen. Im sichtbaren Wochenjournal sechs PipeWire/JACK-Warnungen; wegen fehlender Journalrechte ist es unvollständig. | 16 Pakete angeboten, darunter `cloud-init` aus `noble-security`; kein Neustartmarker. | Lokal an alle Interfaces gebunden sind u. a. SSH 22, SMB 139/445, VNC 5919 sowie Gateway-/Proxyports 19870, 19953, 29840 und 29953. Von S3 waren 22 und 5919 erreichbar, 80/443 nicht. Firewallregeln und vollständige Logs sind als `gandalf-ro` nicht lesbar. |
| S2 `89.116.39.197` | ICMP 0 % Verlust, Ø 0,6 ms; TCP 22/80/443 offen | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. |
| S3 lokal `187.124.191.206` | Load 0,45/0,60/0,31; RAM 3,8/15 GiB; `/` 41/197 GB (22 %), Inodes 4 % | SSH, Docker, Tailscale und unattended-upgrades aktiv; die geprüfte generische Gateway-Unit ist inaktiv, während die agentenspezifischen Gateways auf ihren Ports lauschen. `c3pool_miner.service` weiter fehlgeschlagen. Im sichtbaren Wochenjournal keine Warnungen, aber ohne Journalgruppe ist es unvollständig. | 9 Pakete, darunter Security-Updates für `containerd`, `libheif` und `libtdb`; **Neustartmarker gesetzt**. | OpenClaw-Audit: 0 kritisch, 6 Warnungen. Wesentlich sind gemeinsame Telegram-/Nextcloud-DM-Sitzungen, unvollständig isoliertes Mehrnutzer-Modell und ungepinnte Codex-NPM-Quelle. VNC 5910, Gateway 29941, Port 29951 und 11435 binden öffentlich; Firewallstatus mangels Recht nicht belegt. Audit-Probe auf Altport 18789 scheitert. |
| S4 `167.235.129.145` | ICMP 0 % Verlust, Ø 3,9 ms; TCP 22 offen, 80/443/5919 ohne Antwort | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. Der früher geänderte SSH-Hostschlüssel bleibt unverifiziert. |

## Vermutung

- S1: `lightdm` betrifft wahrscheinlich nur die grafische Anmeldung; die Agenten-Gateways laufen. Ob die öffentlich gebundenen Ports durch eine vorgelagerte Firewall tatsächlich erreichbar sind, ist nicht belegt.
- S3: Die Miner-Unit ist wahrscheinlich der bekannte Altbestand von 2026; belegt ist aktuell nur ihr fehlgeschlagener Zustand. Die Vertrauenskette bleibt bis zur dokumentierten Secret-Rotation offen.
- S2/S4: Ping und TCP 22 belegen Erreichbarkeit, nicht Gesundheit, Aktualität oder Härtung.

## Rat

1. S3 zeitnah im freigegebenen Wartungsfenster sichern, neun Updates installieren, neu starten und danach Gateways sowie Firewall prüfen; DM-Sitzungen trennen und die öffentlichen Bindungen 5910/11435/29941/29951 begrenzen.
2. S1 Updates einplanen; Notwendigkeit und Schutz von SMB, VNC und öffentlichen Gatewayports prüfen.
3. Für S2 und S4 beschränkten Read-only-Zugang wiederherstellen. Bis dahin bleibt deren Wochenprüfung äußerlich.

## KI-Lage der Woche – Fakten

- **11.12.: OpenAI veröffentlichte GPT‑6.3 Astra**, das neue Frontier-Modell für ChatGPT, Codex und API. Neu sind native Audio-/Videoverarbeitung und ein Persistent Mode für stundenlange Aufgaben; die API-Preise bleiben gegenüber 6.2 Astra bei 8 USD Input und 40 USD Output je Million Tokens. OpenAI stuft die Cyberfähigkeit als „Critical“ ein und meldet zugleich einzelne Regressionen beim Überschreiten von Warnungen. [OpenAI-Primärquelle](https://openai.com/index/introducing-gpt-6-3-astra/) · [System Card](https://deploymentsafety.openai.com/gpt-6-3-astra)
- **10.12.: Google veröffentlichte Gemini Transcribe Live 1 und Transcribe 1.** Live unterstützt 88 Sprachen; Batch unterstützt 93 Sprachen, Aufnahmen bis acht Stunden, Wortzeitstempel und bis zu 1.000 Fachbegriffe. [Google-Primärquelle](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- **08.12.: Google veröffentlichte Nano Banana 3.** Das Bildmodell bringt objektgenaue Bearbeitung, transparente Hintergründe, stabilere Figuren und mehrstufige Edits; Ausgaben tragen SynthID und C2PA-Herkunftsdaten. [Google-Primärquelle](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- **08.12.: OpenAI beschrieb den Einsatz von Codex zur koordinierten Reaktion auf kritische Schwachstellen**, einschließlich Analyse, Patch-Entwicklung und Tests mit Partnern. Dies ist ein Sicherheitsprozess, kein neues Modell. [OpenAI-Primärquelle](https://openai.com/index/vulnerability-response-with-ai/)

Der bevorzugte Perplexity-`web_search` war wegen des bekannten fehlenden API-Schlüssels nicht verfügbar. Die Gegenprüfung erfolgte deshalb am 12.12.2026 direkt über die aktuellen Primärseiten von OpenAI und Google.

## KI-Lage – Vermutung und Rat

- **Vermutung:** GPT‑6.3 Astra verschiebt Frontier-Agenten deutlich in Richtung langer, multimodaler Eigenarbeit; die zugleich dokumentierte Warnungsüberschreitung erhöht den Bedarf an engen Berechtigungen und Freigabepunkten.
- **Rat:** Astra zunächst in einer begrenzten Testumgebung prüfen; Persistent Mode nicht mit weitreichenden Produktionsrechten koppeln.
