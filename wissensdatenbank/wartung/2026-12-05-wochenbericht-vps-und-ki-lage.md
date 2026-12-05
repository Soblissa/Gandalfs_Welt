# Wochenbericht VPS und KI-Lage – 5. Dezember 2026

Prüfzeit: 05.12.2026, 06:01–06:04 UTC. S1 ausschließlich per SSH als `gandalf-ro`, S3 lokal und lesend. Für S2 und S4 besteht kein Read-only-Zugang; dort sind nur ICMP und TCP 22/80/443 geprüft.

## Fakten – VPS

| VPS | Erreichbarkeit und Ressourcen | Dienste und Logs | Updates | Sicherheitslage |
|---|---|---|---|---|
| S1 `147.93.120.51` | ICMP 0 % Verlust, Ø 0,9 ms; SSH als `gandalf-ro`; Load 0,14/0,05/0,01 bei 4 vCPU; RAM 2,6/15 GiB; `/` 37/193 GB (19 %), Inodes 4 % | Gateways Chantall, Cheko und user2 sowie Tailscale aktiv. `lightdm` seit dem Neustart am 04.12. fehlgeschlagen. Im sichtbaren Wochenjournal nur fünf PipeWire/JACK-Warnungen; fremde System- und Auth-Logs sind nicht lesbar. | 2 Pakete (`cloud-init`, `qemu-guest-agent`); kein Neustartmarker. | Öffentlich gebunden sind unter anderem SSH 22, SMB 139/445, VNC 5919 und mehrere Gateway-/Proxyports. Firewallregeln und OpenClaw-Audit sind mit `gandalf-ro` nicht lesbar. |
| S2 `89.116.39.197` | ICMP 0 % Verlust, Ø 0,9 ms; TCP 22/80/443 offen | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. |
| S3 lokal `187.124.191.206` | Load 1,63/0,61/0,21 bei 4 vCPU; RAM 3,9/15 GiB; `/` 41/197 GB (22 %), Inodes 4 % | Gateways Gandalf, Konfuzius und Turyia sowie Tailscale aktiv. `c3pool_miner.service` ist weiterhin aktiviert und seit 29.11. mit `203/EXEC` fehlgeschlagen. Das sichtbare Wochenjournal enthält keine Warnungen, ist ohne Journalgruppe aber unvollständig. | 1 Paket (`tailscale`); kein Neustartmarker. | OpenClaw-Audit: 0 kritisch, 6 Warnungen. Wesentlich sind gemeinsame DM-Hauptsitzungen, unvollständig isoliertes Mehrnutzer-Modell, ungepinnte Codex-NPM-Quelle und Klartext-Secrets laut Doctor. VNC 5910 und Gateway 29941 binden öffentlich; Firewallstatus mangels Werkzeug/Recht nicht belegt. Der CLI-Check zielt weiter fälschlich auf Port 18789, der echte Dienst läuft auf 19941. |
| S4 `167.235.129.145` | ICMP 0 % Verlust, Ø 4,1 ms; TCP 22 offen, 80/443 gefiltert oder geschlossen | **Nicht prüfbar** | **Nicht prüfbar** | Kein Read-only-Zugang; innere System- und Schutzlage unbekannt. |

## Vermutung

- S1: Der ausgefallene Displaymanager betrifft wahrscheinlich nur die grafische Anmeldung; die drei geprüften OpenClaw-Gateways laufen. Die tatsächliche externe Erreichbarkeit der auf `0.0.0.0` gebundenen SMB-, VNC- und Gatewayports ist ohne vollständigen externen Portscan und Firewallansicht nicht belegt.
- S3: Die Miner-Unit ist weiterhin das bekannte Artefakt der Kompromittierung vom September; aktiv rechnet sie nachweislich nicht, bleibt aber aktiviert und startet bei jedem Boot erfolglos.
- S2/S4: Aus Ping und drei TCP-Proben folgt keine Aussage über Last, Platte, Dienste, Updates, Logs oder Härtung.

## Rat

1. S3 mit Freigabe priorisieren: Miner-Unit forensisch gesichert endgültig deaktivieren/entfernen, Klartext-Secrets migrieren, DM-Sitzungen trennen und die öffentlichen Bindungen 5910/29941 prüfen.
2. S1 die zwei Updates einspielen; LightDM sowie Notwendigkeit und Schutz von SMB/VNC/öffentlichen Gatewayports prüfen.
3. Für S2 und S4 einen beschränkten `gandalf-ro`-Zugang schaffen. Bis dahin bleibt der Wochencheck dort äußerlich.

## KI-Lage der Woche – Fakten

- 01.12.: Amazon stellte **Ergo** als neues Open-Weights-Modell vor; dies ist der bedeutendste bestätigte Open-Weight-Release der Woche. [Primärmeldung im Google-News-Index](https://news.google.com/search?q=%22Introducing+Amazon+Ergo%22&hl=en-US&gl=US&ceid=US%3Aen) · [Reuters-Index](https://news.google.com/search?q=Reuters+Amazon+open-weight+AI+model+December+1+2026&hl=en-US&gl=US&ceid=US%3Aen)
- 01.12.: Google veröffentlichte **CellGemma**, ein leichtgewichtiges Modell zur Vorhersage zellulärer Reaktionen für die Krebsforschung. [Google-Primärmeldung](https://news.google.com/search?q=site%3Ablog.google+%22CellGemma%3A+Predicting+cell+responses%22&hl=en-US&gl=US&ceid=US%3Aen)
- 01.12.: Google DeepMind stellte **Antigravity** für agentische Arbeitsabläufe in der wissenschaftlichen Literaturarbeit vor; dies ist ein Forschungswerkzeug, kein neues Frontier-Basismodell. [DeepMind-Primärmeldung](https://news.google.com/search?q=site%3Adeepmind.google+%22Google+Antigravity%22&hl=en-US&gl=US&ceid=US%3Aen)
- 30.11.–01.12.: Mehrere Medien berichten, Anthropic pausiere die Freigabe fortgeschrittener Modelle zugunsten zusätzlicher Sicherheitsarbeit. Eine belastbare öffentliche Modellkarte oder Release-Ankündigung liegt damit gerade nicht vor. [PBS-Index](https://news.google.com/search?q=PBS+Anthropic+delays+latest+AI+model+safety+November+30+2026&hl=en-US&gl=US&ceid=US%3Aen)
- Perplexity war wegen des bekannten fehlenden API-Schlüssels nicht nutzbar; der Browser-Fallback scheiterte an der lokalen Gateway-Portabweichung. Die Recherche erfolgte deshalb über direkt abgerufene Primärmeldungen und den aktuellen Google-News-RSS-Index.

## KI-Lage – Vermutung und Rat

- **Vermutung:** Open Weights verbreitern sich mit Amazon Ergo erneut; zugleich verschiebt Anthropic die Frontier-Debatte sichtbar von Leistungswerten zu Freigabesicherheit.
- **Rat:** Ergo zunächst anhand Modellkarte, Lizenz und realen Agenten-Benchmarks prüfen; keine Agentenmodelle allein aufgrund der Ankündigung umstellen.
