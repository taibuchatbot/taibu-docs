# Einstellungen

Öffne **Einstellungen** über das Zahnrad unten in der Seitenleiste. Die Tabs auf der linken Seite sind unten aufgeführt. Für alle Tabs außer Allgemein und Anpassen muss ein Projekt geöffnet sein.

![Einstellungen, Allgemein](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-settings.png)

## Allgemein

Die grundlegenden Einstellungen, die du einmal festlegst:

- **"Sprache"**: **"App-Sprache"**, zugleich die Sprache neuer Projekte.
- **"Startverhalten"**: die Seite, die du beim Öffnen von Taibu zuerst siehst.
- **"Umfang der Hilfe"**: wie ausführlich Taibu seine Arbeit erklärt.
- **"Engine"**: die **"KI-Engine"**, ihre **"Anmeldung"** und **"GitHub"**.
- **"Neue Agenten"**: mit welcher Engine, welchem Modell und welchen Berechtigungen ein neuer Agent startet.
- **"Projekte"**: der **"Projektordner"**.
- **"Lizenz"**, **"Updates"** und **"Version"**.
- **"Zurücksetzen"**: **"App zurücksetzen"** löscht die Einstellungen der App und ihre Projektliste. Dateien auf deinem Datenträger werden nicht gelöscht.

## Anpassen

Hier legst du fest, wie Taibu aussieht und sich verhält. Du kannst diese Einstellungen jederzeit ändern.

![Einstellungen, Anpassen](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-customise.png)

- **"Darstellung"**: **"Dunkles Design"** und **"Vorschau"**, um den ausgewählten Stil in einem Chat anzusehen.
- **"Verhalten"**: zum Beispiel technische Details im Chat.
- **"Vorschläge"**: Vorschläge neben dem Chat, die drei wichtigsten Aufgaben für heute und Vorschläge zur Engine.
- **"Feiern"**: kleine Erfolge und Feiern, wenn etwas erledigt ist.
- **"Start"**: **"Start-Layout"** → **"Start anpassen"**. Siehe [Start](home.md).
- **"Sprachassistent"**: der AssemblyAI API-Schlüssel, die Stimme und der Ort, an dem das Diktat verarbeitet wird. Siehe unten.

## Sprachassistent

Unter **Einstellungen → Anpassen → "Sprachassistent"** aktivierst du die gesprochenen Unterhaltungen mit Taibu.

![Einstellungen, Anpassen, Sprachassistent](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-voice-settings.png)

- **"AssemblyAI API-Schlüssel"**: Füge deinen eigenen Schlüssel ein und klicke auf **"Speichern"**. Über **"AssemblyAI öffnen"** gelangst du zu assemblyai.com, wo du einen Schlüssel erhältst. Mit **"Testen"** prüfst du, ob AssemblyAI ihn akzeptiert, und mit **"Entfernen"** löschst du ihn.
- **"Sprachassistent"**: Mit diesem Schalter kontrollierst du den Datenschutz. Wenn er aktiviert ist, werden deine Äußerungen an den Sprachassistenten und seine gesprochenen Antworten von AssemblyAI auf EU-Servern verarbeitet. Schaltest du ihn aus, wird nichts dorthin übertragen.
- Ohne gespeicherten Schlüssel bleiben die runde Sprachtaste und die Schallwellentaste ausgeblendet. Das ist beabsichtigt und kein Fehler.
- **"Stimme"**: wie Taibu klingt, wenn es laut antwortet.
- **"Diktieren"**: wo die Mikrofontaste im Nachrichtenfeld Sprache in Text umwandelt, auf **"Dieser Computer"** oder bei **"AssemblyAI"**. Für das Diktieren auf diesem Computer ist kein Schlüssel erforderlich und deine Stimme verlässt ihn nie.

Siehe [Sprach- und Bildschirmsteuerung](voice-assistant.md).

## Meine Business-DNA

Was Taibu über dein Unternehmen weiß, zusammengefasst in fünf Karten: **"Wer du bist und was du verkaufst"**, **"Deine Kunden"**, **"Prioritäten dieses Quartals"**, **"Marke und Tonalität"** und **"Von dir genutzte Tools"**. Jeder Agent liest diese Karten. Bearbeite eine Karte selbst oder klicke auf **"Mit Taibu aktualisieren"**, damit ein Agent sie gemeinsam mit dir neu formuliert. Eine Karte, die dein Team mit der Berechtigung **"Darf verwenden"** mit dir teilt, ist schreibgeschützt und zeigt an, wer sie geteilt hat.

![Meine Business-DNA](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-business-dna.png)

## Meine Persona

Wie du schreibst, entscheidest und arbeitest. Taibu lernt dies aus deinen tatsächlichen Entwürfen und ändert es nur mit deiner Zustimmung. **"Aus meiner jüngsten Arbeit lernen"** liest deine neuesten Entwürfe und schlägt Aktualisierungen vor. Nichts wird gespeichert, bevor du zustimmst. Auch deine Textbeispiele befinden sich hier. Siehe [Deine Daten](your-data.md).

## Gedächtnis

Was sich Taibu merkt, einschließlich Suche, Bearbeitung und Import. Siehe [Was sich Taibu merkt](memory.md).

## Verbindungen

Die Tools und Dienste, auf die deine Agenten zugreifen können. Siehe [Verbindungen und Schlüssel](connections.md).

## Schlüssel

Deine API-Schlüssel für dieses Projekt. Füge niemals einen Schlüssel in einen Chat ein, sondern hinterlege ihn hier. Siehe [Verbindungen und Schlüssel](connections.md).

## Sicherheit

Was ein Agent niemals tun darf, wofür er nachfragen muss, was auf dich wartet, was im Hintergrund geprüft und was protokolliert wird. **"Jetzt prüfen"** testet den Sicherheitsgrundschutz der aktuell installierten Engine. Den sicheren Modus für das Projekt aktivierst du hier oder über das Schild in der Titelleiste. Siehe [Sicherheit](security.md).

![Einstellungen, Sicherheit](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-safety.png)

## Aktivitätsprotokoll

Die Aufzeichnung der Aktivitäten von dir und deinen Agenten: welche Aufgaben gestellt wurden, welche Tools ausgeführt wurden und welche Dateien sich geändert haben. Sie bleibt auf diesem Computer und lässt sich in der App nicht deaktivieren. Die Integritätsprüfung erkennt Änderungen an gespeicherten Einträgen. **"Angezeigtes exportieren"** speichert die aktuelle Ansicht.

## Lizenz

Deine Lizenz, die Computer, auf denen sie verwendet wird, sowie für Admins die Lizenzliste, Abrechnung und das Empfehlungsprogramm. Siehe [Lizenz und Abrechnung](licence.md) und [Freunde empfehlen](refer-a-friend.md).

## Skills

Die Skills, die dieses Projekt verwenden kann, jeweils mit einem eigenen Schalter. Siehe [Skills](skills.md).

## Orbit

Eine lebendige Karte von allem, woraus dieses Taibu besteht: Agenten, Tools, Skills, Gedächtnis und Dateien sowie deren Verbindungen. Scrolle zum Zoomen, ziehe zum Verschieben und klicke auf einen Punkt, um Details anzuzeigen. **"Karte durchsuchen"** findet jeden Eintrag, und über die Legende kannst du einzelne Arten ein- oder ausblenden.

![Die Orbit-Karte](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-orbit.png)

## Handy

**"Taibu auf deinem Handy"**: Sende deinen Agenten eine Aufgabe, lies ihre Antworten und genehmige Entwürfe auf deinem iPhone. Deine Arbeit bleibt ausschließlich auf deinem Computer. Das Handy dient als Fernbedienung, und alle Daten werden zwischen beiden Geräten Ende-zu-Ende verschlüsselt. Klicke auf **"Handy koppeln"** und scanne den Code innerhalb von zehn Minuten mit der Taibu App auf deinem iPhone.
