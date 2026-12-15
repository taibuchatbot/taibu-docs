# KI-Engines

Taibu kann mit drei verschiedenen KI-Engines ausgeführt werden. Wähle deine unter **Einstellungen → Allgemein → "KI-Engine"** aus. Deine Projekte, Dateien und Skills bleiben gleich. Nur die KI, die die Arbeit erledigt, ändert sich.

## Die drei Engines

| | Claude Code | OpenAI Codex | Lokales Modell (Ollama) |
|---|---|---|---|
| **Das brauchst du** | Claude-Abo (Pro/Max) | ChatGPT-Abo (Plus/Pro/Team) | Einen ausreichend leistungsfähigen Computer, sonst nichts |
| **Kosten** | Dein bestehendes Abo | Dein bestehendes Abo | Kostenlos, läuft auf deinem Computer |
| **Internet** | Erforderlich | Erforderlich | **Nicht erforderlich**, vollständig offline |
| **Qualität** | Am besten, das vollständige Erlebnis | Sehr gut | Abhängig vom Modell und deiner Hardware, bei komplexen Aufgaben mit mehreren Schritten deutlich schwächer |
| **Skills (/onboard, /audit…)** | Nativ | Ja, Taibu kopiert sie dorthin, wo Codex danach sucht | Ja, beachte aber den Hinweis unten |
| **Routinen** | Ja | Ja | Nicht empfohlen |
| **Tools verbinden (MCP)** | Ja | Ja, mit eigener Registry | Ja, wie bei Codex |
| **Gmail / Drive / Calendar** | Ja | **Nein**, das sind Konnektoren des Claude-Kontos | **Nein** |

**Unsere Empfehlung:** Claude Code für das vollständige Erlebnis. Codex, wenn du bereits für ChatGPT, aber nicht für Claude bezahlst. Lokale Modelle, wenn Datenschutz oder die Offline-Nutzung wichtiger sind als eine ausgereifte Bedienung.

## Claude Code (Standard)

1. Installieren: Das Anmeldefenster enthält eine Schaltfläche zum Installieren. Beim ersten Start installiert Taibu Claude Code für dich.
2. Melde dich mit deinem Claude-Abo an. Die App führt dich durch den Vorgang.

## OpenAI Codex

1. Öffne das Anmeldefenster für Codex. Klicke beim ersten Start unten im Anmeldefenster auf **"Hast du stattdessen ChatGPT? OpenAI Codex verwenden"**. Später kannst du über die Schaltfläche unter dem Nachrichtenfeld **OpenAI Codex** als Engine eines Agenten auswählen.
2. Klicke auf **"OpenAI Codex installieren"**. Taibu lädt das Programm von OpenAI herunter, etwa 200 MB, prüft es anhand der von OpenAI veröffentlichten Prüfsumme und legt es in deinem Benutzerordner ab. Du brauchst weder Node.js noch ein Terminal.
3. Klicke auf **"Mit ChatGPT anmelden"** und melde dich im Browser mit deinem ChatGPT-Konto an, Plus, Pro oder Team.
4. Das war alles. Deine Projektanweisungen funktionieren automatisch, denn der Arbeitsbereich enthält eine `AGENTS.md`, die Codex liest.

Wenn Codex bereits auf dem Computer installiert ist, zum Beispiel mit npm, verwendet Taibu diese Installation und überspringt Schritt 2.

Taibu startet Codex mit der unterstützten Option für Verzeichnisse ohne Repository. Deshalb funktioniert ein neues Taibu-Projekt auch dann, wenn es nicht als Git-Repository initialisiert wurde. Du musst nicht extra `git init` ausführen, nur um die KI zu verwenden.

## Lokales Modell (Ollama)

Läuft vollständig auf deinem Computer: Nichts verlässt deinen Rechner. Gut geeignet für sensible Daten und die Offline-Nutzung.

1. Installiere [Ollama](https://ollama.com) und lade ein Coding-Modell herunter, zum Beispiel: `ollama pull gpt-oss:20b`
2. Installiere Codex, das das lokale Modell steuert: Das Anmeldefenster für das lokale Modell enthält die Schaltfläche **"OpenAI Codex installieren"**.
3. Einstellungen → Allgemein → "KI-Engine" → **Lokales Modell (Ollama)**. In der Modellauswahl werden alle in Ollama verfügbaren Modelle angezeigt.

**Realistische Erwartungen:** Ein lokales Modell ist nicht Claude, und der Unterschied ist größer, als es zunächst scheint. Taibu gibt einem lokalen Modell dieselben Anweisungen, Erinnerungen und Skills wie jeder anderen Engine. Die technische Grundlage ist also nicht der begrenzende Faktor, sondern das Modell selbst. Ein kleines Modell, etwa 4B, denkt lange nach und schafft es dann nicht, ein Tool aufzurufen. Dadurch kann es keine Dateien bearbeiten, Befehle ausführen oder verbundene Tools verwenden. Nutze 20B oder größer, wenn das Modell tatsächlich Aufgaben erledigen und nicht nur Text schreiben soll. Teste deinen tatsächlichen Arbeitsablauf, bevor du dich dafür entscheidest.

Geplante Routinen mit einem lokalen Modell werden aus demselben Grund nicht empfohlen: Ein unbeaufsichtigter Durchlauf, der keine Tools verwenden kann, liefert keine brauchbaren Ergebnisse.

## Was sich beim Wechsel ändert

Taibu sorgt bei jeder Engine für dasselbe Nutzungserlebnis und übernimmt die Anpassungen für dich:

- **Deine Anweisungen** werden direkt an Claude übermittelt und bei den anderen Engines über `AGENTS.md`, die sie automatisch lesen.
- **Deine Skills** werden in den Ordner kopiert, in dem die jeweilige Engine danach sucht. Claude liest `.claude/skills`, Codex und lokale Modelle lesen `.agents/skills`. Du musst dich nicht darum kümmern.
- **Slash-Befehle** wie `/onboard` funktionieren überall. Nur Claude erkennt sie selbstständig. Bei anderen Engines erweitert Taibu den Befehl vor dem Senden.
- **Routinen** werden mit der von dir ausgewählten Engine ausgeführt. Auf der Seite Routinen siehst du, welche Engine verwendet wird. Außerdem wirst du gewarnt, wenn sie nicht bereit ist.
- **Verbundene Tools** werden für jede Engine separat verwaltet: Claude und Codex führen jeweils eine eigene Liste. Ein mit einer Engine verbundenes Tool ist daher bei der anderen nicht automatisch verfügbar.

Zwei Dinge sind ausschließlich mit Claude verfügbar: **Gmail, Google Drive und Google Calendar**, weil es sich dabei um Konnektoren deines Anthropic-Kontos handelt und nicht um Komponenten, die Taibu installiert. Das gilt auch für die **Mindestberechtigungsstufe**, die in jedem Modus gefährliche Befehle blockiert. Bei anderen Engines werden geplante Aufgaben stattdessen in einer Sandbox ausgeführt, die sie auf dein Projekt beschränkt.

Abmelden: **Einstellungen → Allgemein → "Abmelden"**, neben **"Erneut anmelden"**, meldet Claude oder ChatGPT auf diesem Computer ab. Du kannst dich jederzeit wieder anmelden.

## Engines wechseln

Der Wechsel erfolgt sofort und ist sicher: Er ändert nur, welche KI antwortet, nicht deine Daten. Jede Chatsitzung gehört zu einer Engine. Sende nach dem Wechsel eine neue Nachricht. Die neue Engine übernimmt das Projekt anhand seiner Dateien (CLAUDE.md / AGENTS.md, memory.md, context/).
