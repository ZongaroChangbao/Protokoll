# Changelog

Alle nennenswerten Änderungen an diesem Projekt.
Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionierung nach [SemVer](https://semver.org/lang/de/).

## [1.1.0] – 2026-07-04

### Hinzugefügt
- Titel und Datum werden automatisch aus den Notizen erkannt und in den Protokollkopf übernommen
- Notizen werden automatisch lokal zwischengespeichert und beim Öffnen wiederhergestellt
- Automatisches Deployment nach GitHub Pages via GitHub Actions
- CI-Check (HTML-Gerüst + JavaScript-Syntax) bei jedem Push
- LICENSE (MIT), CHANGELOG, .gitignore

### Behoben
- Fristerkennung robuster (`bis zum Freitag`, `bis Ende der Woche`, `bis 10.07.`)
- Namen mit Sonderzeichen (z. B. Ayşe) werden korrekt als Teilnehmer erkannt
- Wörter wie `Grund:` oder `Thema:` werden nicht mehr fälschlich als Teilnehmer gewertet

### Oberfläche
- Die Eingabekarte glüht bei Fokus (klarer Hinweis, wo man gerade tippt)
- Zeilen im Ergebnis heben sich beim Überfahren hervor; Button-Feedback und Fokus-Ringe
- Auf dem Handy keine überhohe Leerkarte mehr; Systemeinstellung „weniger Bewegung“ wird respektiert

## [1.0.0] – 2026-07-02

### Hinzugefügt
- Erste Version: Notizen → strukturiertes Protokoll (Zusammenfassung, Entscheidungen, Aufgaben mit Verantwortlichen/Fristen, offene Punkte); Demo-Heuristik und optionaler Ollama-Modus; Markdown-Export
