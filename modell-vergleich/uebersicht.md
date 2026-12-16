# Modell-Uebersicht

**Stand:** 2026-12-16. Preise in **US-Dollar je 1 Million
Token** fuer Standard-Echtzeitverarbeitung, angegeben als **Input / Output**;
abweichende Originalwaehrungen sind ausdruecklich mit ihrem Symbol markiert.
Cache-, Batch-, Flex-, regionale und Langkontext-Aufschlaege sind nicht
eingerechnet. `—` bedeutet: kein direkter Tokenpreis des Herstellers.

**Status:** **Aktuell** = heutige Hauptgeneration, **Vorgaenger** = noch
verfuegbar, aber nicht mehr erste Wahl, **veraltet/abgekuendigt** = nicht fuer
neue Integrationen einplanen.

## Anthropic (USA)

| Modell | Preis | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| Claude Fable 5.2 | 8 / 40 | Aktuell | Nein | Neue Spezialklasse; guenstiger als 5.1, Cache-Treffer 0,20 |
| Claude Mythos 5.2 | 8 / 40 | Aktuell, begrenzt verfuegbar | Nein | Neues Spezialmodell mit eingeschraenktem Zugang; Cache-Treffer 0,20 |
| Claude Fable 5.1 / Mythos 5.1 | 10 / 50 | **Vorgaenger** | Nein | Durch 5.2 abgeloest; Mythos nur begrenzt verfuegbar |
| Claude Fable 5 / Mythos 5 | 10 / 50 | **Vorgaenger** | Nein | Aeltere Spezialklasse; Cache-Treffer 1; Mythos nur begrenzt verfuegbar |
| Claude Opus 5.5 | 4 / 20 | Aktuell | Nein | Neues Spitzenmodell; Cache-Treffer 0,20 |
| Claude Opus 5 | 5 / 25 | **Vorgaenger** | Nein | Durch Opus 5.5 guenstiger und leistungsseitig abgeloest |
| Claude Sonnet 5.5 | 2 / 10 | Aktuell | Nein | Neuer Preis-Leistungs-Standard; Cache-Treffer 0,10 |
| Claude Sonnet 5 | 2 / 10 | **Vorgaenger** | Nein | Einfuehrungspreis wurde dauerhaft gemacht, aber durch Sonnet 5.5 abgeloest |
| Claude Haiku 5.5 | 0,10 / 0,50 bis 100k Input | Aktuell | Nein | Neue Niedrigpreisklasse; ueber 100k Input 0,50 / 2,50, Cache-Treffer 0,01 bzw. 0,05 |
| Claude Haiku 4.5 | 1 / 5 | **Vorgaenger** | Nein | Durch Haiku 5.5 abgeloest |
| Claude Opus 4.6–4.8 / Sonnet 4.6 | 5 / 25 bzw. 3 / 15 | Vorgaenger | Nein | Weiter nutzbar; nicht mehr Hauptgeneration |
| Claude Opus 4.5 | 5 / 25 | **veraltet/abgekuendigt** | Nein | Seit 23.11.2026 deprecated; Abschaltung der Claude-API-Version am 22.01.2027, Ersatz: Opus 5.5 |
| Claude Sonnet 4.5 | 3 / 15 | **veraltet/retirert** | Nein | Seit 30.11.2026 auf Anthropic-Plattformen abgeschaltet; nur noch bei einzelnen Cloudpartnern, Ersatz: Sonnet 5.5 |
| Claude Opus 4/4.1, Sonnet 4, Haiku 3.5 | 15 / 75, 3 / 15, 0,80 / 4 | **veraltet/abgekuendigt** | Nein | Bei Anthropic retirert; teils noch ueber Cloudpartner |

## OpenAI (USA)

| Modell | Preis | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| GPT-6.3 Astra | 8 / 40 | Aktuell | Nein | Neues Spitzenmodell; Langkontext 16 / 60, Cache-Input 0,40 / 0,80 |
| GPT-6.2 Astra | 8 / 40 | **Vorgaenger** | Nein | Durch GPT-6.3 Astra zum gleichen Grundpreis abgeloest; Langkontext 16 / 60 |
| GPT-6.2 Sol | 2 / 10 | Aktuell | Nein | Neuer Standard; Langkontext 4 / 15, Cache-Input 0,10 / 0,20 |
| GPT-6 Astra | 10 / 50 | **Vorgaenger** | Nein | Durch GPT-6.2 Astra guenstiger abgeloest; Langkontext 20 / 75 |
| GPT-6.1 Sol | 2 / 10 | **Vorgaenger** | Nein | Durch GPT-6.2 Sol zum gleichen Grundpreis abgeloest |
| GPT-6.1 Terra | 1 / 5 | Aktuell | Nein | Neue Mittelklasse zwischen Sol und Luna; Langkontext 2 / 7,50, Cache-Input 0,05 / 0,10 |
| GPT-6 Sol | 2 / 10 | **Vorgaenger** | Nein | Gleicher Grundpreis, aber durch GPT-6.1 Sol abgeloest |
| GPT-6 Luna | 0,10 / 0,50 | Aktuell | Nein | Neue Niedrigpreisklasse; Langkontext 0,20 / 0,75 |
| GPT-5.6 Sol / Terra / Luna | 5 / 30; 2 / 12; 0,20 / 1,20 | **Vorgaenger** | Nein | Sol-Aktionspreis ist beendet; durch GPT-6-Familie ueberholt |
| GPT-5.5 / GPT-5.5 Pro | 5 / 30 bzw. 30 / 180 | Vorgaenger | Nein | Weiter teuer; durch 5.6/6 ueberholt |
| GPT-5.4 / mini | 2,50 / 15; 0,75 / 4,50 | Vorgaenger | Nein | Weiter gelistet, aber durch 5.6 ueberholt |
| GPT-5.4 nano | 0,20 / 1,25 | **Vorgaenger** | Nein | Weiter offiziell bepreist; nicht mehr aktuelle Niedrigpreisklasse |
| GPT-5 mini / nano | 0,25 / 2 bzw. 0,05 / 0,40 | **Vorgaenger** | Nein | Weiter offiziell bepreist; durch GPT-6 Luna ueberholt |
| o3 | 2 / 8 | **Vorgaenger** | Nein | Weiter offiziell bepreist; aeltere explizite Reasoning-Reihe |
| o4-mini | 1,10 / 4,40 | Vorgaenger | Nein | Aeltere explizite Reasoning-Reihe |
| gpt-oss 120B / 20B | Selbstbetrieb | Aktuell offen | Ja | Open-Weight; Infrastruktur statt Tokenpreis |

## Google (USA)

| Modell | Preis | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| Gemini 4 Carbon | 4 / 20 | Aktuell | Nein | Leistungsstaerkstes Reasoning-Modell mit bis zu 1M Outputtoken; Einfuehrungspreis ist beendet |
| Gemini 4 Argon | 4 / 20 | **veraltet/umgeleitet** | Nein | Deprecated; Aufrufe werden seit 15.12.2026 automatisch zu Gemini 4 Carbon und dessen Preis umgeleitet |
| Gemini 4 Neon | 3 / 15 | Aktuell | Nein | Neue Frontier-Klasse fuer komplexe Softwareentwicklung, Wissensarbeit und Wissenschaft; 1M Kontext und bis zu 1M Outputtoken |
| Gemini 4 Hydrogen | 1,50 / 7,50 | Aktuell | Nein | Neue schnelle Gemini-4-Klasse fuer Coding und Agenten; 1M Kontext und bis zu 1M Outputtoken |
| Gemini 3.8 Flash | 0,75 / 3,75 | Aktuell, Aktionspreis bis 31.12.2026 | Nein | Neuester Flash; ab 2027 laut Preisseite 1,50 / 7,50 |
| Gemini 3.6 Flash | 0,75 / 3,75 | Vorgaenger | Nein | Offiziell als vorherige Flash-Generation bezeichnet; ab 01.01.2027 1,50 / 7,50 |
| Gemini 3.1 Pro Preview | 2 / 12 | **Vorgaenger**, Preview | Nein | Als Spitzenmodell durch Gemini 4 Argon abgeloest; ueber 200k Inputtoken: 4 / 18 |
| Gemini 3.5 Flash-Lite | 0,30 / 2,50 | Aktuell | Nein | Neue guenstige Flash-Lite-Klasse; Batch 0,15 / 1,25 |
| Gemini 3.1 Flash-Lite | 0,25 / 1,50 | Vorgaenger | Nein | Text/Bild/Video; Audio-Input kostet 0,50; durch 3.5 Flash-Lite abgeloest |
| Gemini 2.5 Pro | — | **veraltet/umgeleitet** | Nein | Nicht mehr eigenstaendig bepreist; API-Aufrufe werden seit 01.12.2026 zu Gemini 3.8 Flash umgeleitet und zu dessen Preis berechnet |
| Gemini 2.5 Flash | — | **veraltet/umgeleitet** | Nein | Nicht mehr eigenstaendig bepreist; API-Aufrufe werden seit 01.12.2026 zu Gemini 3.5 Flash-Lite umgeleitet und zu dessen Preis berechnet |
| Gemini 2.5 Flash-Lite | 0,10 / 0,40 | **Vorgaenger**, guenstig | Nein | Niedriger als die neue 3.5-Klasse, aber nicht mehr aktuelle Generation |
| Gemma 4 | Selbstbetrieb | Aktuelle offene Familie | Ja | Neue offene Generation; lokal betreibbar, Infrastruktur statt Tokenpreis |
| Gemma 3 | Selbstbetrieb | **Vorgaenger** | Ja | Durch Gemma 4 als Hauptgeneration abgeloest |

## Moonshot AI / Kimi (China)

| Modell | Preis | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| Kimi K3.1 Pro | ¥13 / ¥68 | Aktuell | Nein* | Flaggschiff fuer lange Coding- und Wissensaufgaben, 1.048.576 Token Kontext; Cache-Treffer ¥1,30; Highspeed ¥26 / ¥136 |
| Kimi K3 | ¥20 / ¥100 | **Vorgaenger** | Nein* | Durch K3.1 Pro abgeloest; 1.048.576 Token Kontext, Cache-Treffer ¥2 |
| Kimi K2.7 Code | ¥6,50 / ¥27 | **veraltet/abgekuendigt** | Nein* | Ab 31.10.2026 nicht mehr fuer neue Nutzer; Abschaltung aller K2-Modelle Ende Dezember 2026 angekuendigt |
| Kimi K2.6 | ¥6,50 / ¥27 | **veraltet/abgekuendigt** | Nein* | Ab 31.10.2026 nicht mehr fuer neue Nutzer; Abschaltung aller K2-Modelle Ende Dezember 2026 angekuendigt |
| Kimi K2.5 / K2 | — | **veraltet/abgekuendigt** | Je nach veroeffentlichtem Checkpoint | Nicht mehr bepreist; Moonshot kuendigt die Abschaltung aller K2-API-Modelle Ende Dezember 2026 an |

\* `Lokal` bezieht sich hier auf die konkret bepreiste API-Version. Ein
separater offener Checkpoint ist nicht automatisch dieselbe API-Version.
Moonshot weist diese Preise auf der chinesischen Kimi-Plattform offiziell in
Renminbi aus; eine Dollarumrechnung wird wegen Wechselkursschwankungen bewusst
nicht als Listenpreis ausgegeben.

## Alibaba Cloud / Qwen (China)

Alibaba staffelt Preise nach Bereitstellungsraum und Eingabelaenge. Die
Tabelle verwendet fuer die Max-Reihe den offiziellen Endpunkt **China
(Beijing)** und die jeweils erste Eingabestufe; Aktionspreise der Konsole
sind nicht eingerechnet. Der internationale Preis von Qwen4-Max liegt
abweichend bei 1,50 / 4,50.

| Modell | Preis | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| Qwen4-Max | 1,413 / 4,24 | Aktuell | Nein | Neues geschlossenes API-Flaggschiff, bis 1M Kontext; Thinking und Non-Thinking |
| Qwen3.8-Max | 1,65 / 4,951 | **Vorgaenger** | Nein | Durch Qwen4-Max abgeloest; bis 1M Kontext |
| Qwen3.7-Max | 1,65 / 4,951 | Vorgaenger | Nein | China-(Beijing)-Preis; durch 3.8-Max ueberholt |
| Qwen3.7-Plus | 0,40 / 1,60 bis 256k Input | Aktuell | Nein | Internationaler Listenpreis; Thinking und Non-Thinking, ueber 256k: 1,20 / 4,80 |
| Qwen3.6-Plus | 0,50 / 3 bis 256k Input | **Vorgaenger** | Nein | Durch Qwen3.7-Plus abgeloest; ueber 256k: 2 / 6 |
| Qwen3-Max | 0,359 / 1,434 (bis 32k) | Vorgaenger | Nein | API-Max ist nicht Open-Weight; Preis steigt ab 32k und 128k Kontext |
| Qwen4-35B-A3B | Selbstbetrieb | Aktuell offen | Ja | Neues Apache-2.0-MoE-Modell; 35B gesamt, 3B je Token aktiv, rund 1M Kontext und Bildverstaendnis |
| Qwen3-2507 235B-A22B | Selbstbetrieb | Aktuell offen | Ja | Open-Weight-Flaggschiff; 256k, optional bis 1M Kontext |
| Qwen3-2507 30B-A3B / 4B | Selbstbetrieb | **Vorgaenger** | Ja | Workstation- bzw. kompakte Klasse; 30B-A3B durch Qwen4-35B-A3B ueberholt |
| Qwen3-2504 | Selbstbetrieb | **Vorgaenger** | Ja | Durch die 2507-Checkpoints ersetzt |

## DeepSeek (China)

DeepSeek hat zeitabhaengige Preise. Angegeben ist **Peak / Off-Peak** fuer
Cache-Miss-Input und Output; Cache-Treffer sind nochmals deutlich billiger.
Peak gilt laut Hersteller Montag bis Freitag 01:00–04:00 und 06:00–10:00 UTC.

| Modell | Peak (Input/Output) · Off-Peak (Input/Output) | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| DeepSeek V4.1 Flash (`deepseek-flash`) | 0,30 / 1,20 · 0,15 / 0,60 | Aktuell | Nein* | 1M Kontext, Vision; Cache-Treffer 0,006 · 0,003 |
| DeepSeek V4 Pro (`deepseek-v4-pro`) | 1,32 / 3,96 · 0,66 / 1,98 | Aktuell | Nein* | 1M Kontext; API-Betrieb nach dem 14.09.2026 fortgesetzt |
| DeepSeek V4 Flash / V4 Flash Vision Exp | — | **veraltet/abgekuendigt** | Nein* | Modellversionen retirert; alte API-Namen liefern nun V4.1 Flash zum neuen Preis |
| DeepSeek V3.2 / R2 / V3 | — | **Vorgaenger** | Modellabhaengig | Nicht mehr auf der aktuellen API-Preisseite; alte Schaetzpreise entfernt |

\* Die Tabelle bewertet die angebotene API-Version; fuer Selbstbetrieb
muessen Lizenz und konkret veroeffentlichter Checkpoint getrennt geprueft
werden.

## Meta / Llama (USA)

Meta weist fuer Llama auf der offiziellen Modellseite **keinen direkten
Tokenpreis** aus. Preise fremder Hosts sind Anbieterpreise und werden deshalb
nicht als Meta-Preis dargestellt.

| Modell | Preis | Status | Lokal | Einordnung |
|---|---:|---|---|---|
| Llama 4 Maverick 17B-128E | Selbstbetrieb / Drittanbieter | Aktuell | Ja | Offenes MoE-Modell, bis 1M Kontext |
| Llama 4 Scout 17B-16E | Selbstbetrieb / Drittanbieter | Aktuell | Ja | Offenes MoE-Modell, bis 10M Kontext |
| Llama 4 Behemoth | — | **nicht als Download gelistet** | Nein | Nicht als verfuegbares Modell einpreisen |
| Llama 3.3 70B | Selbstbetrieb / Drittanbieter | Vorgaenger | Ja | 128k Kontext, breit unterstuetzt |
| Llama 3.2 1B/3B und Vision 11B/90B | Selbstbetrieb / Drittanbieter | Vorgaenger | Ja | Kleine bzw. multimodale Varianten |

## Kurze Einordnung

| Bedarf | Erste Wahl aus dieser Preispruefung |
|---|---|
| ausgewogener geschlossener Standardagent | Claude Sonnet 5.5, GPT-6.2 Sol; preisbewusst GPT-6.1 Terra |
| schwierigste Aufgaben, Preis zweitrangig | Gemini 4 Carbon/Neon, GPT-6.3 Astra, Claude Opus 5.5 |
| guenstige Massenverarbeitung | Claude Haiku 5.5, GPT-6 Luna, Gemini 2.5 Flash-Lite, DeepSeek V4.1 Flash |
| Coding | Kimi K3.1 Pro, Claude Sonnet 5.5, GPT-6.2 Sol, Gemini 4 Hydrogen |
| sehr langer Kontext | Gemini 4 Carbon, Kimi K3.1 Pro, DeepSeek V4; lokal Llama 4 Scout |
| lokal und kontrollierbar | Qwen4-35B-A3B, Qwen3-2507 235B-A22B, Llama 4, Gemma 4, gpt-oss |

Chinesische Anbieter werden gleichrangig nach Eignung, Preis, Offenheit und
Betriebsrisiko beurteilt. Herkunft ersetzt weder technische Pruefung noch
Datenschutzpruefung.

## Primaerquellen (am 2026-12-16 abgerufen)

- [Anthropic: Claude API pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Anthropic: Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [OpenAI: API pricing](https://developers.openai.com/api/docs/pricing)
- [Google: Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Google: Gemini API deprecations](https://ai.google.dev/gemini-api/docs/deprecations)
- [Moonshot/Kimi: Modellpreise](https://platform.kimi.ai/docs/pricing/chat)
- [Alibaba Cloud: Model Studio pricing](https://www.alibabacloud.com/help/en/model-studio/model-pricing)
- [Qwen: offizielle Qwen3-Modellliste](https://github.com/QwenLM/Qwen3)
- [Qwen: Qwen4-35B-A3B Modellkarte](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [DeepSeek: Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/)
- [Meta: offizielle Llama-Modelle](https://github.com/meta-llama/llama-models)

Aktualisierungsrhythmus: **jeden Mittwoch 08:05 UTC**, gekoppelt an das
KI-News-Briefing.
