# Wochenbericht VPS und KI-Lage – 19. Dezember 2026

Prüfzeit: 19.12.2026, 06:01–06:07 UTC. S1 ausschließlich per SSH als `gandalf-ro`, S3 lokal und lesend. Für S2 und S4 besteht kein Read-only-Zugang; dort wurden nur ICMP und ausgewählte TCP-Ports geprüft.

## Fakten – VPS

| VPS | Erreichbarkeit und Ressourcen | Dienste und Logs | Updates | Sicherheitslage |
|---|---|---|---|---|
| S1 `147.93.120.51` | ICMP 0 % Verlust, Ø 0,6 ms; SSH als `gandalf-ro`; Load 2,04/1,64/1,34; RAM 5,4/15 GiB; `/` 40/193 GB (21 %), Inodes 4 % | SSH, Tailscale, unattended-upgrades und Gateways Chantall/Cheko/user2 aktiv. `lightdm` fehlgeschlagen. Im sichtbaren Wochenjournal vier PipeWire/JACK-Warnungen; fremde System-/Auth-Logs sind nicht lesbar. | 26 Pakete aktualisierbar, 1 zurückgehalten; viele aus `noble-security`, darunter curl, GStreamer, Perl und Samba; kein Neustartmarker. | Lokal an alle Interfaces gebunden sind u. a. SSH 22, SMB 139/445, VNC 5919 sowie Gateway-/Proxyports 19870, 19953, 29840 und 29953. Von S3 waren 22 und 5919 erreichbar. Firewall und OpenClaw-Audit sind als `gandalf-ro` nicht lesbar. |
| S2 `89.116.39.197` | ICMP 0 % Verlust, Ø 1,0 ms; TCP 22/80/443 offen | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. |
| S3 lokal `187.124.191.206` | Load 0,73/0,71/0,37; RAM 4,0/15 GiB; `/` 41/197 GB (22 %), Inodes 4 % | SSH, Tailscale, unattended-upgrades und Gateways Gandalf/Konfuzius/Turyia aktiv. `c3pool_miner.service` weiter aktiviert und mit Status 203/EXEC fehlgeschlagen. Im sichtbaren Wochenjournal nur fehlgeschlagene eigene `sudo`-Versuche; ohne Journalgruppe ist die Sicht unvollständig. | 1 Paket (`tailscale`); **Neustartmarker gesetzt**. | OpenClaw-Audit: 0 kritisch, 6 Warnungen. Wesentlich: gemeinsame Telegram-/Nextcloud-DM-Sitzungen, unvollständig isoliertes Mehrnutzer-Modell, ungepinnte Codex-NPM-Quelle und erfolglose Probe auf Altport 18789. Öffentlich gebunden sind VNC 5910, Gateways 29941/29951 und 11435; Firewall mangels Recht nicht belegt. Nach der dokumentierten Root-Kompromittierung bleibt der Host nicht vertrauenswürdig. |
| S4 `167.235.129.145` | ICMP 0 % Verlust, Ø 4,7 ms; TCP 22 offen, 80/443/5919 ohne Antwort | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. Der früher geänderte SSH-Hostschlüssel bleibt unverifiziert. |

## Vermutung

- S1: Die höhere, aber bei 4 vCPU noch unkritische Last ist eine Momentaufnahme. `lightdm` betrifft wahrscheinlich nur die grafische Anmeldung; die Agenten-Gateways laufen.
- S3: Die Miner-Unit ist wahrscheinlich der bekannte Altbestand; belegt ist aktuell nur ihr aktivierter, fehlgeschlagener Zustand. Die Vertrauenskette bleibt bis zur vollständigen Neuaufsetzung beziehungsweise dokumentierten Secret-Rotation offen.
- S2/S4: Ping und offene Ports belegen Erreichbarkeit, nicht Gesundheit, Aktualität oder Härtung.

## Rat

1. S3 im freigegebenen Wartungsfenster sichern, Tailscale aktualisieren und neu starten; danach Gateways prüfen. Anschließend die bekannte Kompromittierung durch saubere Neuaufsetzung abschließen, DM-Sitzungen trennen und öffentliche Bindungen begrenzen.
2. S1 die 27 Updates zeitnah im Wartungsfenster installieren und anschließend Dienste prüfen; Schutzbedarf von VNC, SMB und öffentlichen Gatewayports klären.
3. Für S2 und S4 beschränkte Read-only-Zugänge bereitstellen und den S4-Hostschlüssel unabhängig bestätigen.

## KI-Lage der Woche – Fakten

- **18.12.: OpenAI veröffentlichte GPT‑Live‑1.2** für ChatGPT und API. Das Echtzeitmodell verarbeitet Sprache und Video gleichzeitig; Live-Video und Bildschirmfreigabe sind in den mobilen Apps verfügbar. [OpenAI-Primärquelle](https://openai.com/index/introducing-gpt-live-1-2/)
- **17.12.: Mistral veröffentlichte die Open-Weight-Vorschau Mistral 5 Nano und Flash.** Nano hat 95B Parameter (7B aktiv), Flash 422B (24B aktiv); Gewichte stehen zum Download bereit, allerdings unter einer modifizierten MIT-Lizenz mit Einschränkungen für große Unternehmen und Modellhoster. [Mistral-Primärquelle](https://mistral.ai/news/mistral-5/)
- **16.12.: Google stellte Gemini Titanium vor**, ein stark zugangsbeschränktes Frontier-Cybersecurity-Modell für geprüfte Partner. Google berichtet unter anderem 140 zuvor unbekannte Chromium-Schwachstellen und mehr als 100 Zero-Days aus einem 48-Stunden-Test; diese Herstellerangaben sind noch keine unabhängige Bestätigung. [Google-Primärquelle](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- **15.12.: OpenAI beschrieb modellgesteuerte, zur Laufzeit adaptive Exploit-Entwicklung mit GPT‑6 Cyber** an einer NGINX-HTTP/2-Schwachstelle. Das ist ein deutlicher Dual-Use-Sicherheitsschritt, kein allgemeines Modellrelease. [OpenAI-Primärquelle](https://openai.com/index/dynamic-weird-machine-programming/)

Der bevorzugte Perplexity-`web_search` war wegen des erneut fehlenden API-Schlüssels nicht verfügbar. Die Gegenprüfung erfolgte am 19.12.2026 direkt über aktuelle Primärquellen.

## KI-Lage – Vermutung und Rat

- **Vermutung:** Echtzeit-Multimodalität wird zum Standardprodukt, während spezialisierte Cybermodelle die Geschwindigkeit von Angriff und Abwehr zugleich erhöhen.
- **Rat:** Open-Weight-Modelle vor Einsatz auf Lizenz und eigene Benchmarks prüfen; Cybermodelle nur in eng begrenzten, protokollierten Umgebungen mit menschlicher Freigabe einsetzen.
