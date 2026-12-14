# Woran sich Taibu erinnert

Taibu merkt sich deine Arbeit über Monate hinweg. Alles wird als einfache Dateien in deinem Projekt gespeichert, die du lesen, bearbeiten oder löschen kannst.

Öffne **Einstellungen → "Gedächtnis"**. Du kannst auch einen beliebigen Agenten fragen: „Woran erinnerst du dich zu …?“

![Der Gedächtnisbereich](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-memory.png)

## Drei Ebenen und die zugehörigen Dateien

| Ebene | Speicherort | Inhalt |
|---|---|---|
| **Konsolidierter Wissensstand** | `memory.md` | Eine kurze, sorgfältig zusammengestellte Zusammenfassung dessen, was über dich und deine Arbeit besonders wichtig ist. Sie wird bewusst kurz gehalten, weil sie in jede einzelne Unterhaltung geladen wird |
| **Strukturierte Erinnerungen** | `memory/facts/<name>.md`, eine Datei pro Fakt | Ein dauerhafter Fakt pro Datei: eine Entscheidung, eine Korrektur, eine Präferenz, ein Preis, ein Kunde oder ein von dir verwendetes Tool. Ersetzte Fakten werden nach `memory/facts/archived/` verschoben |
| **Chronik** | `memory/journal/<year-month>.md`, plus `memory/today.md` | Ein nur ergänzbares Protokoll, Monat für Monat, sowie eine kurze Zusammenfassung der heutigen Arbeit. Nichts wird verworfen |

Es gibt noch eine weitere Datei: `memory/recall.mjs`. Das ist das kleine Suchprogramm, das Taibu über deine strukturierten Erinnerungen laufen lässt, wenn du nach etwas länger Zurückliegendem fragst.

## So werden Erinnerungen gespeichert

Dafür gibt es drei Möglichkeiten. Alle drei führen zu denselben Dateien:

1. **Automatisch nach jedem Austausch.** Die App prüft, was gerade passiert ist, und erfasst alles, was wie ein dauerhaft relevanter Fakt wirkt.
2. **Durch Taibu während deiner Arbeit.** Wenn du eine Entscheidung triffst oder korrigierst, eine Präferenz nennst oder etwas zu deiner Konfiguration erwähnst, speichert Taibu den Fakt sofort, statt auf den automatischen Durchlauf zu warten.
3. **Durch dich.** Alles im Gedächtnisbereich kann bearbeitet werden. Mit „Als Text bearbeiten“ öffnest du die unverarbeitete Datei `memory.md`, um sie zu überarbeiten.

Eine strukturierte Erinnerung besteht nicht nur aus einem Satz. Für jede Erinnerung wird festgehalten, **wann sie erfasst wurde, welcher Agent sie erfasst hat, aus welcher Unterhaltung sie stammt, wer sie geäußert hat, wie deine genauen Worte lauteten, welche Dateien geprüft werden sollten, wie wichtig sie ist und ob sie noch aktuell ist**. Dadurch lässt sich eine Antwort auch Monate später überprüfen, statt nur eine Vermutung zu sein.

## Was Taibu wann liest

Dieser Punkt ist wichtig, denn er erklärt, warum Taibu manche Dinge sofort weiß und nach anderen erst suchen muss.

**Wird immer in jede Nachricht geladen:**

- `memory.md`, der konsolidierte Wissensstand
- eine Übersicht deiner neuesten und wichtigsten strukturierten Erinnerungen
- `memory/today.md`

**Wird nur bei Bedarf geöffnet:** die vollständigen Faktendateien, die monatliche Chronik und alle anderen Inhalte in deinem Projekt. Ältere oder spezifischere Zusammenhänge werden über die Erinnerungssuche abgerufen und nicht ständig mitgeführt.

Deshalb wird der konsolidierte Wissensstand kurz gehalten. Taibu muss diesen Teil nie erst nachschlagen. Er sollte daher enthalten, was allgemein über dich zutrifft, und nicht jedes Detail, das du jemals erwähnt hast.

## Erinnerungssuche

Frage in beliebigen Worten nach etwas, das Monate zurückliegt. Taibu durchsucht seine strukturierten Erinnerungen und antwortet **mit Quellenangaben**: Datei, Datum, Urheber der Aussage und deine genauen Worte.

Wenn Taibu nichts findet, teilt es dir das mit, statt zu raten. Du kannst dieselbe Suche auch selbst über das Feld oben im Gedächtnisbereich durchführen.

Die Erinnerungssuche liest die Faktendateien. Wenn dein Wissen bisher nur in `memory.md` gespeichert wurde, kann sie nichts durchsuchen. Taibu weist dich in diesem Fall darauf hin.

## Deinen Verlauf importieren

Klicke beim ersten Mal auf **"Frühere Unterhaltungen importieren"**. Taibu wandelt deinen vorhandenen Chatverlauf in durchsuchbare Erinnerungen um. So beginnst du mit allem, was du Taibu bereits mitgeteilt hast.

## Ordnung halten

Füge die Routine **"Speicher aufräumen"** hinzu. Taibu konsolidiert deine Erinnerungen dann wöchentlich: Es führt Duplikate zusammen, archiviert veraltete Fakten und übernimmt wiederkehrende Themen in den konsolidierten Wissensstand. Wichtige und bestätigte Fakten werden nie automatisch entfernt.

## Datenschutz

Das Gedächtnis wird lokal gespeichert. Es besteht aus gewöhnlichen Dateien in deinem Projektordner. Nichts davon wird an einen Taibu-Server gesendet.

Eine Erinnerung **ohne Geltungsbereich ist privat** und verlässt deinen Computer nie. Das ist die Standardeinstellung. Wenn du einem einzelnen Fakt einen Team-Geltungsbereich zuweist, gilt dies nur für Teams, die noch Team Classic verwenden. In Team 2.0 wird das von dir geteilte Unternehmenswissen unter „Unternehmen“ und „Playbook“ gespeichert. Der Gedächtnisordner selbst kann nicht geteilt werden. Weitere Informationen findest du unter [Unternehmen und dein Team](team.md).

Zwei Dateien werden unabhängig von den Freigabeeinstellungen nie mit einem Team geteilt: deine Antworten aus dem Onboarding (`intake.md`) und dein persönliches Profil (`context/persona.md`). Weitere Informationen zu den übrigen Daten, die Taibu über dich speichert, findest du unter [Deine Daten](your-data.md).
