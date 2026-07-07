# PROTOKOLL · Meeting-Notizen strukturieren

[![Deploy](https://github.com/DEIN-GITHUB-NAME/protokoll-meeting-assistent/actions/workflows/deploy.yml/badge.svg)](https://github.com/DEIN-GITHUB-NAME/protokoll-meeting-assistent/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Rohe Meeting-Notizen rein, fertiges Protokoll raus: Zusammenfassung, Entscheidungen, Aufgaben mit Verantwortlichen und Fristen, offene Punkte. Läuft komplett lokal – wahlweise mit Offline-Heuristik oder mit einem lokalen Sprachmodell über Ollama.

**Live-Demo:** https://DEIN-GITHUB-NAME.github.io/protokoll-meeting-assistent/
Aktuelle Version: **1.1.0** – siehe [CHANGELOG](CHANGELOG.md).

## Warum

Meeting-Nachbereitung kostet pro Termin 15–30 Minuten. PROTOKOLL macht daraus einen Klick – und weil alles lokal läuft, dürfen auch vertrauliche Notizen hinein. Das ist der entscheidende Unterschied zu Cloud-Tools: kein Datenschutz-Freigabeprozess nötig.

## Features

- **Zwei Modi:** Demo (regelbasierte Heuristik, funktioniert überall sofort) und Ollama (lokales LLM, JSON-Schema-Antwort)
- **Erkennt Struktur in chaotischen Notizen:** `@Namen`, `TODO:`-Zeilen, „beschlossen“, Fragezeichen, Fristen wie „bis Freitag“ oder „bis 10.07.“
- **Titel und Datum automatisch** aus den Notizen erkannt und in den Protokollkopf übernommen
- **Aufgaben mit Verantwortlichen und Fristen** als Badges, Teilnehmerliste automatisch
- **Auto-Speicher:** Notizen werden lokal zwischengespeichert und beim Öffnen wiederhergestellt
- **Markdown-Export:** in die Zwischenablage kopieren oder als `.md` herunterladen (fertig für Slack, Notion, Wiki)
- **Sauberes Fehlerverhalten:** Ist Ollama nicht erreichbar, gibt es eine klare Meldung samt Heuristik-Fallback

## Nutzung

1. `index.html` im Browser öffnen, Notizen einfügen (oder „Beispiel laden“).
2. „Protokoll erstellen“ klicken – fertig. Für den Ollama-Modus: Server starten und ggf. `OLLAMA_ORIGINS=*` setzen, wenn die Datei per Doppelklick (file://) geöffnet wird.

## Tech-Stack

Vanilla HTML, CSS und JavaScript in einer Datei. Ollama-Anbindung über `fetch` gegen `/api/chat` mit `format: "json"`. Keine weiteren Abhängigkeiten.

## Automatisiertes Deployment

Bei jedem Push auf `main` läuft `.github/workflows/deploy.yml`:

1. **Validierung** – `.github/validate.js` prüft HTML-Gerüst und JavaScript-Syntax; schlägt der Check fehl, wird nicht veröffentlicht.
2. **Deployment** – die Seite geht automatisch auf GitHub Pages live.

Einmalig nötig: unter *Settings → Pages → Source* **GitHub Actions** wählen.

## Screenshot

Bild unter `docs/screenshot.png` ablegen und hier verlinken.

## Roadmap

- [ ] Mehrere Protokolle lokal archivieren und durchsuchen
- [ ] Vorlagen für wiederkehrende Meeting-Typen (Standup, Retro, Kundengespräch)
- [ ] Direkter Export nach Outlook/ICS für Folgetermine

## GitHub-Setup

**Description:** `Meeting-Notizen → strukturiertes Protokoll (Entscheidungen, Aufgaben, offene Punkte). Lokal per Ollama oder Offline-Heuristik.`

**Topics:** `meeting-notes` `ollama` `local-llm` `productivity` `single-file` `vanilla-js` `privacy` `markdown`

## Lizenz

MIT – frei nutzbar, auch kommerziell. Siehe [LICENSE](LICENSE).
