# Deine Daten: Was Taibu über dich schreibt

Taibu speichert sein Wissen in gewöhnlichen Dateien in deinem Projektordner. Auf den Servern von Taibu gibt es keine lesbare Kopie. Was du mit einem Team teilst, wird auf deinem Computer verschlüsselt und in der unternehmenseigenen Supabase gespeichert. Bei älteren Team Classic-Teams wird der gewählte Übertragungsdienst verwendet. Nur die Geräte des Teams besitzen den Schlüssel. Diese Seite zeigt dir, was die einzelnen Dateien enthalten, wie sie beschrieben werden und welche davon jemals an Teammitglieder übertragen werden können.

Du kannst jede dieser Dateien über den Dateibaum auf der linken Seite öffnen.

## Du persönlich

| Datei | Wie sie beschrieben wird | Was sie enthält |
|---|---|---|
| `intake.md` | Der Einrichtungsassistent und danach **Einstellungen → "Meine Unternehmens-DNA"**. Textbeispiele findest du unter **"Meine Persona"** | Deine sieben Antworten: wer du bist und was du verkaufst, ein oder zwei Beispiele deiner Texte, deine Prioritäten für das Quartal, wo deine Einnahmen eingehen, wo du mit anderen kommunizierst, wo deine Dokumente gespeichert sind und womit du den Großteil deiner Woche verbringst |
| `context/persona.md` | **Einstellungen → "Meine Persona"**: von dir bearbeitet oder nach deiner Freigabe jeder einzelnen Änderung über **"Aus meiner jüngsten Arbeit lernen"**, die Fähigkeit `/learn-me` | Dein digitaler Zwilling: deine Ausdrucksweise und Stilregeln, was du erreichen möchtest und warum, wie du Entscheidungen triffst, was dir gefällt und was dich stört sowie die Menschen in deinem Umfeld |

**Keine dieser beiden Dateien wird jemals mit einem Team geteilt.** Sie sind auf der Synchronisierungsebene gesperrt und bleiben deshalb auf deinem Computer, selbst wenn jemand den Ordner freigibt, in dem sie gespeichert sind. Sie sorgen außerdem dafür, dass Taibu wie du klingt und nicht wie ein beliebiger Assistent. Es lohnt sich daher, sie aktuell zu halten.

`persona.md` wird nie ohne dein Wissen neu geschrieben. Taibu schlägt Änderungen anhand konkreter Belege vor, also anhand deiner tatsächlichen Entwürfe und Korrekturen. Du bestätigst jede Änderung einzeln.

![Einstellungen, Meine Persona](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-persona.png)

## Dein Unternehmen

| Datei | Was hineingehört |
|---|---|
| `company/offer.md` | Was du verkaufst, deine Preise und was dich von anderen unterscheidet |
| `company/icp.md` | An wen du verkaufst, welches Problem diese Personen haben und wo du sie findest |
| `company/strategy.md` | Wohin sich das Unternehmen entwickelt und was gerade wichtig ist |
| `company/sops/<process>.md` | Eine Datei pro wiederholbarem Prozess: wie wir X erledigen |

Das sind die Karten unter **Einstellungen → "Meine Unternehmens-DNA"** und die Abschnitte unter **Unternehmen → "Handbuch"**. Sie füllen sich während deiner Arbeit.

![Einstellungen, Meine Unternehmens-DNA](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-business-dna.png)

 Beschreibe, wie etwas erledigt wird, lege einen Preis fest, definiere eine Kundengruppe oder gib eine Richtung vor. Taibu schreibt die Information in die richtige Datei und teilt dir in einer Zeile mit, was gespeichert wurde.

Diese Trennung ist wichtig: **`company/` enthält das Wissen des Unternehmens und kann mit einem Team geteilt werden. `context/persona.md` und `intake.md` beschreiben dich und dürfen nicht geteilt werden.** Genau deshalb befinden sie sich in getrennten Ordnern.

## Entscheidungen, Referenzen, Verbindungen

| Datei oder Ordner | Bedeutung |
|---|---|
| `decisions/log.md` | Datierte Entscheidungen mit der jeweiligen Begründung. Wenn du eine Entscheidung triffst, bietet Taibu an, sie zu protokollieren |
| `references/` | Methoden, Textbeispiele und eine Anleitung für jedes verbundene Tool. `references/voice.md` enthält das Sprachregister, in dem Taibu schreibt |
| `connections.md` | Das Verzeichnis aller Systeme, die Taibu kennt, unabhängig davon, ob sie verbunden sind. **Führe `/audit` aus, um den tatsächlichen Status zu sehen** |
| `.env` | Deine API-Schlüssel. Sie werden nie geteilt oder im Chat angezeigt und über **Einstellungen → "Schlüssel"** eingetragen, nicht manuell |

## Deine Anweisungen

`CLAUDE.md` im Stammverzeichnis des Projekts ist die Datei mit deinen dauerhaften Anweisungen: wie Taibu mit dir arbeiten soll, wo sich Inhalte befinden und welche Regeln eingehalten werden müssen. Sie wird zu Beginn jeder Unterhaltung geladen. `AGENTS.md` erfüllt dieselbe Funktion für die OpenAI Codex-Engine.

Du kannst diese Datei bearbeiten. Wenn du merkst, dass du eine Anweisung im Chat immer wieder gibst, trage sie stattdessen dort ein. Sie gilt dann ab diesem Zeitpunkt.

Wenn du in einem Team arbeitest, erscheinen die gemeinsamen Regeln deines Admins in einem gekennzeichneten Block in dieser Datei. Alles außerhalb dieses Blocks bleibt dir überlassen.

## Speicher

Die drei Speicherebenen `memory.md`, `memory/facts/` und `memory/journal/` werden auf einer eigenen Seite beschrieben. Siehe **Woran sich Taibu erinnert**.

## Das Protokoll

Taibu protokolliert, was in der App geschieht: deine Anfragen, jedes von einem Agenten ausgeführte Tool und dessen Parameter sowie Dateien, die von der App geschrieben, umbenannt oder gelöscht wurden. Dadurch gibt es auf die Frage, was geschehen ist, jederzeit eine klare Antwort statt bloßer Erinnerungen.

Drei Eigenschaften machen dieses Protokoll besonders nützlich:

- **Es ist immer aktiv.** Weder du noch Taibu können es deaktivieren. Ein Protokoll, das sich vor einer Aktion ausschalten lässt, ist kein verlässliches Protokoll.
- **Es kann nicht bearbeitet werden.** Jeder Eintrag ist kryptografisch mit dem vorherigen verknüpft. Wird ein Eintrag geändert oder entfernt, sind alle nachfolgenden Einträge ungültig. Unter **Einstellungen → Protokoll** siehst du, ob das Protokoll intakt ist. Falls etwas verändert wurde, wird dort der erste ungültige Eintrag genannt.
- **Eine unabhängige Stelle bestätigt es.** Taibu sendet in regelmäßigen Abständen eine Prüfsumme des Protokolls an einen unabhängigen Zeitstempeldienst, aber keine weiteren Daten. Damit lässt sich belegen, dass das Protokoll zu diesem Zeitpunkt exakt in diesem Zustand vorhanden war. Deine Eingaben, Dateien und Pfade verlassen den Computer nie. Übertragen wird lediglich eine 32 Zeichen lange Prüfsumme.

Passwörter und API-Schlüssel werden entfernt, bevor etwas protokolliert wird.

**Speicherort:** Das Protokoll liegt in einem eigenen Ordner von Taibu auf deinem Computer und nicht in deinem Projekt. Daher wird es nie von Teamfreigaben erfasst, und die KI kann nicht darauf schreiben.

**Wer es lesen kann:** du. Es wird nie hochgeladen, und MGR Tech Solutions erhält es nicht. Falls du jemals nachweisen musst, was geschehen ist, kannst du das Protokoll bereitstellen. Jeder kann es mit dem in Taibu enthaltenen Prüfprogramm kontrollieren.

**Was es nicht macht:** Es zeichnet auf, was angefordert und was ausgeführt wurde, aber nicht jede Antwort der KI. Außerdem kann nichts auf deinem eigenen Computer verhindern, dass jemand mit Administratorrechten den gesamten Ordner löscht. Garantiert wird, dass ein noch vorhandenes Protokoll nicht unbemerkt verändert wurde.

## Von der App verwaltete Arbeitsdaten

Der Ordner `.taibu/` enthält die internen Verwaltungsdaten der App: deine Chats, die unter „Freigaben“ wartenden Entwürfe, die von deinen Routinen erstellten Berichte sowie deine Teamschlüssel und den Synchronisierungsstatus. Du musst diesen Ordner nicht öffnen und solltest ihn am besten unverändert lassen.

## Was deinen Computer verlassen kann

| Daten | Werden übertragen? |
|---|---|
| `intake.md`, `context/persona.md`, `.env` | **Niemals** |
| Speicher ohne Bereichszuordnung | **Niemals**, und keine Bereichszuordnung ist die Standardeinstellung |
| `company/`, `references/`, `decisions/`, Fähigkeiten, Speicher mit Bereichszuordnung | Nur wenn dein Admin den Ordner für einen Bereich freigegeben hat, dem du angehörst, und nur verschlüsselt |
| Taibu Cloud-Teamübertragung | Verschlüsselte Pfade und verschlüsselte Objekte sowie eine zufällige Team-ID, ein Gerätefingerabdruck, Größenangaben und Zeitstempel. Keine lesbaren Namen, Bereiche, Berechtigungen, Berichte oder Inhalte freigegebener Dateien |
| Lesbare Arbeitsinhalte an MGR Tech Solutions | **Niemals.** Taibu Cloud kann die gespeicherten Objekte nicht entschlüsseln |
| Dein Lizenzschlüssel, eine anonyme Computer-ID und deine E-Mail-Adresse | Werden bei der Aktivierung und bei jedem Start der App übertragen, um die Gültigkeit der Lizenz zu prüfen |
| Eine Prüfsumme des Protokolls | Wird an einen unabhängigen Zeitstempeldienst gesendet. 32 Zeichen, keine Inhalte |
| Anfragen an dein KI-Modell | Werden unter deinem eigenen Konto und gemäß den jeweiligen Bedingungen an den von dir gewählten Anbieter Anthropic oder OpenAI gesendet |

Alle oben genannten Daten sind einfache Textdateien. Du kannst sie in jedem beliebigen Editor öffnen, sichern, in git speichern oder löschen. Wenn du Taibu nicht mehr verwendest, bleibt dein Wissen genau dort, wo es ist.
