# Wochenbericht VPS und KI-Lage – 5. Dezember 2026

Prüfzeit: 05.12.2026, 06:06–06:08 UTC. S1 ausschließlich per SSH als `gandalf-ro`, S3 lokal und lesend. Für S2 und S4 besteht kein Read-only-Zugang; dort sind nur ICMP und TCP 22/80/443 geprüft.

## Fakten – VPS

| VPS | Erreichbarkeit und Ressourcen | Dienste und Logs | Updates | Sicherheitslage |
|---|---|---|---|---|
| S1 `147.93.120.51` | ICMP 0 % Verlust, Ø 1,0 ms; SSH als `gandalf-ro`; Load 0,01/0,03/0,00 bei 4 vCPU; RAM 2,6/15 GiB; `/` 37/193 GB (19 %), Inodes 4 % | SSH, Docker, Tailscale und unattended-upgrades aktiv; Gatewayports lauschen. `lightdm` seit dem Neustart am 04.12. fehlgeschlagen. Im sichtbaren Wochenjournal nur sieben PipeWire/JACK-Warnungen; fremde System- und Auth-Logs sind nicht lesbar. | 2 Pakete (`cloud-init`, `qemu-guest-agent`); kein Neustartmarker. | Lokal an alle Interfaces gebunden sind u. a. SSH 22, SMB 139/445, VNC 5919 und mehrere Gateway-/Proxyports; vom S3-Prüfpunkt war nur 22 erreichbar, 80/443 liefen in Timeouts. Firewallregeln und OpenClaw-Audit sind mit `gandalf-ro` nicht lesbar. |
| S2 `89.116.39.197` | ICMP 0 % Verlust, Ø 0,6 ms; TCP 22/80/443 offen | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. |
| S3 lokal `187.124.191.206` | Load 0,62/0,73/0,40 bei 4 vCPU; RAM 3,8/15 GiB; `/` 41/197 GB (22 %), Inodes 4 % | SSH, Docker, Tailscale und unattended-upgrades aktiv; Gatewayprozess lauscht auf 19941/29941. `c3pool_miner.service` bleibt fehlgeschlagen. Das sichtbare Wochenjournal enthält keine Warnungen, ist ohne Journalgruppe aber unvollständig. | 1 Paket (`tailscale`); kein Neustartmarker. | OpenClaw-Audit: 0 kritisch, 6 Warnungen. Wesentlich: gemeinsame DM-Hauptsitzungen, unvollständig isoliertes Mehrnutzer-Modell, ungepinnte Codex-NPM-Quelle und Klartext-Secrets. Zusätzlich fehlen ein Command-Owner und Teile der Sitzungsintegrität. VNC 5910 und Gateway 29941 binden öffentlich; Firewallstatus mangels Recht nicht belegt. Der CLI-Check zielt weiter fälschlich auf Port 18789. |
| S4 `167.235.129.145` | ICMP 0 % Verlust, Ø 3,9 ms; TCP 22 offen, 80/443 vom Prüfpunkt nicht erreichbar | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. |

## Vermutung

- S1: Der ausgefallene Displaymanager betrifft wahrscheinlich nur die grafische Anmeldung; die Gatewayports lauschen weiterhin. Die tatsächliche externe Erreichbarkeit der auf `0.0.0.0` gebundenen SMB-, VNC- und Gatewayports ist ohne vollständigen externen Portscan und Firewallansicht nicht belegt.
- S3: Die Miner-Unit ist wahrscheinlich das bekannte Artefakt der Kompromittierung vom September; belegt ist hier nur ihr fehlgeschlagener Zustand, nicht ihre historische Ursache.
- S2/S4: Aus Ping und drei TCP-Proben folgt keine Aussage über Last, Platte, Dienste, Updates, Logs oder Härtung.

## Rat

1. S3 mit Freigabe priorisieren: Miner-Unit forensisch gesichert endgültig deaktivieren/entfernen, Klartext-Secrets migrieren, DM-Sitzungen trennen, Command-Owner setzen und die Bindungen 5910/29941 prüfen.
2. S1 die zwei Updates einspielen; LightDM sowie Notwendigkeit und Schutz von SMB/VNC/öffentlichen Gatewayports prüfen.
3. Für S2 und S4 einen beschränkten `gandalf-ro`-Zugang schaffen. Bis dahin bleibt der Wochencheck dort äußerlich.

## KI-Lage der Woche – Fakten

- 01.12.: Amazon stellte **Ergo** als neues Open-Weights-Modell vor; dies ist der bedeutendste bestätigte Open-Weight-Release der Woche. [Primärmeldung im Google-News-Index](https://news.google.com/search?q=%22Introducing+Amazon+Ergo%22&hl=en-US&gl=US&ceid=US%3Aen) · [Reuters-Index](https://news.google.com/search?q=Reuters+Amazon+open-weight+AI+model+December+1+2026&hl=en-US&gl=US&ceid=US%3Aen)
- 01.12.: Google veröffentlichte **CellGemma**, ein leichtgewichtiges Modell zur Vorhersage zellulärer Reaktionen für die Krebsforschung. [Google-Primärmeldung](https://news.google.com/search?q=site%3Ablog.google+%22CellGemma%3A+Predicting+cell+responses%22&hl=en-US&gl=US&ceid=US%3Aen)
- 01.12.: Google DeepMind stellte **Antigravity** für agentische Arbeitsabläufe in der wissenschaftlichen Literaturarbeit vor; dies ist ein Forschungswerkzeug, kein neues Frontier-Basismodell. [DeepMind-Primärmeldung](https://news.google.com/search?q=site%3Adeepmind.google+%22Google+Antigravity%22&hl=en-US&gl=US&ceid=US%3Aen)
- 30.11.–01.12.: Mehrere Medien berichten, Anthropic pausiere die Freigabe fortgeschrittener Modelle zugunsten zusätzlicher Sicherheitsarbeit. Eine belastbare öffentliche Modellkarte oder Release-Ankündigung liegt damit gerade nicht vor. [PBS-Index](https://news.google.com/search?q=PBS+Anthropic+delays+latest+AI+model+safety+November+30+2026&hl=en-US&gl=US&ceid=US%3Aen)
- Der bevorzugte `web_search`-Aufruf scheiterte am fehlenden Perplexity-API-Schlüssel. Frische Gegenprüfung erfolgte deshalb per `web_fetch` am Google-News-RSS-Index (Stand 05.12., 06:08 UTC) mit Primärtreffern von Amazon und Google DeepMind sowie Reuters-Abgleich.

## KI-Lage – Vermutung und Rat

- **Vermutung:** Open Weights verbreitern sich mit Amazon Ergo erneut; zugleich verschiebt Anthropic die Frontier-Debatte sichtbar von Leistungswerten zu Freigabesicherheit.
- **Rat:** Ergo zunächst anhand Modellkarte, Lizenz und realen Agenten-Benchmarks prüfen; keine Agentenmodelle allein aufgrund der Ankündigung umstellen.
