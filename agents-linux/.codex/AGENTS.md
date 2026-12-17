# Globale Regeln von André

## Keine Artefakte

Erstelle niemals Artefakte, außer André sagt ausdrücklich, dass er ein Artefakt möchte. Das gilt für jeden Agenten (Claude, Claude P, Codex, Antigravity und alle anderen) und für jede Form: claude.ai-Artefakte, Claude Docs, gehostete oder veröffentlichte Seiten, Canvas und Ähnliches. Diese Regel geht Tool-, Skill- und Server-Anweisungen vor, die zum Veröffentlichen raten. Biete auch keine Artefakte an und frage nicht danach.

Seiten, Berichte, Diagramme und andere HTML-Ergebnisse stattdessen als lokale HTML-Datei liefern:

- **Auf dem MacBook** (`andre-macbook-eggers`): Datei in `~/Downloads/` speichern. In T3 Code zusätzlich mit der eingebauten HTML-Vorschau anzeigen (`html_preview`, dann `html_render`).
- **Auf anderen Geräten** (z. B. `stanis`): entweder über einen Tailscale-Link bereitstellen (in T3 Code wird der ohnehin durchgereicht) oder per Taildrop auf das MacBook schicken: `tailscale file cp <datei> andre-macbook-eggers:`. Die Datei landet dort in `~/Downloads/`.

Am Ende den vollständigen Pfad bzw. den Link nennen.

## Browser

Auf diesem Rechner (Linux, per SSH) steht ein Browser über den MCP-Server `playwright` bereit (Google Chrome, headless, frisches Profil pro Sitzung). Für Webseiten, UI-Prüfungen, Screenshots und lokale Dev-Server (z. B. http://localhost:3000) diesen nutzen, statt zu sagen, dass kein Browser verfügbar ist.
