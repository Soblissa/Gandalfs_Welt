# Cheko meldet semantische Suche fälschlich als deaktiviert

- Datum/Uhrzeit UTC: 2026-12-13, 09:39–09:41
- Symptom: Chefkoch behauptet seit dem 12.12., die semantische Suche sei deaktiviert.
- Ursache(n): Noch nicht abschließend geklärt; der Live-Status widerspricht der Behauptung.
- Fix: Kein Eingriff erforderlich. Read-only-Prüfung auf S1 durchgeführt.
- Befund: `openclaw-gateway@cheko` aktiv; Memory-Status `dirty=false`; 203 Dateien/1.432 Chunks; Provider Ollama mit `nomic-embed-text`; Vektorindex `complete`, `semanticAvailable=true`, 768 Dimensionen; Embedding-Probe erfolgreich; Indexidentität gültig; keine Scan-Probleme.
- Backups: Keine Änderung, daher kein Backup erforderlich.
- Lernpunkte: Chefkochs Aussage ist derzeit kein verlässlicher Indikator für den Memory-Backend-Zustand. Bei Wiederholung die konkrete Antwort und möglichst den verwendeten Befehl/Anlass sichern.
- Offene Punkte: Prüfen, ob ein Prompt/Skill den Zustand fälschlich behauptet oder ob nur eine bestimmte Sitzung bzw. ein bestimmter Suchmodus betroffen ist.
