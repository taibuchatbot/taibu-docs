# Team-Apps

Eine Team-App ist eine App, die dein gesamtes Team gemeinsam nutzt: geteilte Tabellen mit Live-Daten, Kommentaren, Dateien und Zuweisungen sowie optional einer eigenen Ansicht. Die Daten bleiben verschlüsselt in der unternehmenseigenen Supabase-Instanz, und alle sehen dieselben Zeilen.

Team-Apps benötigen ein Team in der unternehmenseigenen Supabase-Instanz und den Tarif Business. Apps, die nur du verwendest, findest du auf der Seite [Apps](apps.md).

![Tabelle einer Team-App](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-team-app.png)

## Wie erstelle ich eine Team-App?

1. Öffne **Apps** unter **"Mehr"** in der Navigationsleiste und suche nach **"Team-Apps"**.
2. Klicke auf **"Neue Team-App"** und beginne mit **"Leere App"**, **"CRM"** für Kunden und Verkaufschancen auf einem Board oder **"Team-Aufgaben"** für ein gemeinsames Aufgaben-Board.
3. Gib einen **"Name"** und unter **"Wofür ist er da?"** einen Zweck ein. Klicke dann auf **"Für das Team erstellen"**.
4. Lege mit **"Wähle aus, wer Zugriff hat"** fest, wer die App erhält. Das funktioniert genauso wie beim Teilen anderer Inhalte, siehe [Unternehmen und dein Team](team.md).

Bitte Taibu anschließend, die benötigten Tabellen und Felder hinzuzufügen, zum Beispiel: „Füge eine Tabelle für unsere Laptops hinzu, in der steht, wer welchen Laptop hat und in welchem Zustand er ist.“ **"Taibu fragen"** in der App funktioniert genauso.

## Mit Zeilen arbeiten

- Wechsle zwischen der **"Tabelle"** und der **"Board"**-Ansicht. Mit **"Suchen"** und **"Filtern"** grenzt du die Liste ein.
- Mit **"Hinzufügen"** erstellst du eine neue Zeile. Klicke auf eine Zeile, um sie zu öffnen und zu ändern. Unter **"Verlauf"** siehst du Version für Version, wer was geändert hat.
- Wenn jemand eine Zeile geändert hat, während du sie bearbeitet hast, wird deine Änderung nicht gespeichert und du siehst die neuesten Werte. Nimm deine Änderung erneut vor.
- Eine gelöschte Zeile kannst du wiederherstellen: Wähle **"Gelöschte Zeilen anzeigen"** und dann **"Wiederherstellen"**.

Wer was ändern darf, hängt von der Tabelle ab: alle, nur die von dir hinzugefügten Zeilen oder Zeilen, die dir gehören, wobei Gruppenleitungen alle Zeilen ändern können, oder ausschließlich Lesezugriff. Die App zeigt dir, welche Regel gilt.

![Eine Zeile mit Kommentaren und Dateien](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-team-app-row.png)

## Dateien, Kommentare und Mitteilungen

- **Dateien in einer Zeile**: Wähle **"Anhängen"** oder ziehe Dateien auf die Zeile. Jede Datei darf bis zu 10 MB groß sein und wird verschlüsselt.
- **"Kommentare"**: Gib **@** ein, um jemanden zu erwähnen. Die Person erhält eine Mitteilung über das Glockensymbol.
- **Mitteilungen**: Eine Team-App kann eine Mitteilung an eine Person oder Gruppe senden. Mitteilungen und Erwähnungen erscheinen beim Glockensymbol mit **"Zeile öffnen"**.

## Aus einer Zeile zuweisen

Mit **"Zuweisen"** wird eine Zeile zu einer Zuweisung für eine Person oder Gruppe. Verwende dazu **"An"**, **"Was tun"** und **"Details"**. Bei einer Gruppe erhält jede Person eine eigene Zuweisung. Unter **"Tabelleneinstellungen"** kannst du mit **"Wenn eine Zuweisung erledigt ist"** automatisch ein Feld in der Zeile festlegen, zum Beispiel den Status auf Geprüft setzen.

## Agenten-Buttons

Füge unter **"Tabelleneinstellungen"** → **"Agenten-Buttons"** Buttons hinzu, die eine Zeile mit einer festgelegten Anweisung an den persönlichen Agenten der jeweiligen Person übergeben, zum Beispiel „Schreibe einen Wartungshinweis für dieses Gerät“. Wenn du einen solchen Button verwendest, erscheint zunächst **"An deinen Agenten senden?"** mit dem genauen Inhalt, der gesendet wird. Für jede Änderung, die der Agent anschließend im Team vornimmt, wird erneut eine einzelne Freigabekarte angezeigt.

## CSV-Import, Export und Sicherung

- **"CSV importieren"**: Wähle eine Datei mit bis zu 2 MB aus und ordne jeder Spalte ein Feld zu. Fehlerhafte Zeilen werden übersprungen und aufgelistet.
- **"CSV exportieren"**: Speichert die Zeilen in deinem Projekt.
- **"App sichern"**: Speichert eine vollständige Kopie in deinem Projekt.

## Benutzerdefinierte Ansichten

Eine Team-App kann anstelle der einfachen Datenansicht eine eigene Ansicht haben, zum Beispiel ein Dashboard, ein Formular oder ein individuell angeordnetes Board. Bitte einen Agenten, eine solche Ansicht zu erstellen.

- Eine neue Version der Ansicht ist eine **"Vorschau, nicht veröffentlicht"**, die nur die Person sieht, die sie erstellt hat. Sie enthält die echten Daten und berücksichtigt deren Berechtigungen.
- Die Teameigentümerin oder der Teameigentümer gibt jede Version frei: zuerst **"Ansehen"**, dann **"Freigeben"** oder **"Ablehnen"**. Bis dahin verwenden alle anderen weiterhin die Live-Version.
- Unter **"Versionen"** kann die Eigentümerin oder der Eigentümer **"Auf diese Version zurücksetzen"** oder **"Diese Ansicht deaktivieren"** wählen. Dadurch wird wieder die Datenansicht angezeigt.
- Ansichten sind abgeschottet: Sie können ausschließlich über Taibu die app-eigenen Daten lesen und ändern. Bevor eine Zeile hinzugefügt, geändert oder gelöscht, eine Datei angehängt, ein Kommentar geschrieben, eine Zuweisung erstellt oder eine Mitteilung gesendet wird, wird die Person um Bestätigung gebeten.

## Für Agenten

Agenten arbeiten über den Helfer `node .taibu/bin/team.mjs` mit Team-Apps:

- `team.mjs data help` listet alle Funktionen auf: Apps, Tabellen (define, alter), Zeilen (list, get, add, update, remove, restore, batch, history), Änderungen, Dateien, Kommentare, Mitteilungen, Zuweisungen, Agenten-Buttons, Import, Export, Sicherung und Wiederherstellung.
- `team.mjs app help` behandelt benutzerdefinierte Ansichten: example, check, preview, publish und versions.

Lesezugriffe werden sofort ausgeführt. Jede Änderung wartet auf die Freigabekarte der jeweiligen Person.
