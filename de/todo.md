# Aufgaben

Alles, wofür es eine Person braucht, in einer Liste: Entscheidungen, Passwörter und Schlüssel, Anrufe und Überprüfungen. Taibu fügt Einträge hinzu, wenn etwas nur von dir erledigt werden kann. Dein Team kann dir Aufgaben zuweisen und du kannst eigene hinzufügen.

Öffne **Aufgaben** in der Seitenleiste. Auf der Startseite findest du dieselbe Liste unter **"Nur du kannst das erledigen"**.

![Aufgaben mit „Dir zugewiesen“](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-todo.png)

## Wie füge ich eine Aufgabe hinzu?

Gib sie unter **"Füge etwas hinzu und drücke dann Enter"** ein und drücke Enter.

Klicke auf eine Aufgabe, um sie umzubenennen. Hake sie mit **"Als erledigt markieren"** ab. Erledigte Einträge werden unter **"Fertig"** eingeklappt. Mit **"Wieder öffnen"** kannst du einen Eintrag erneut öffnen. **"Entfernen"** löscht ihn. Du kannst das Löschen rückgängig machen.

## Wenn Taibu etwas hinzufügt

Agenten tragen Dinge hier ein, statt sie in einer Antwort zu verstecken:

- eine Entscheidung, die nur du treffen kannst
- ein Passwort oder einen API-Schlüssel, den sie nicht erfinden dürfen
- etwas, das deine Freigabe erfordert, oder einen Anruf, den du tätigen musst

Jeder Eintrag ist mit **"Von Taibu"** samt dem Agenten, der ihn erstellt hat, oder mit **"Du"** gekennzeichnet. Außerdem zeigt er den Kontext, den der Agent hinterlassen hat.

## Dir zugewiesen

In einem Team zeigt **"Dir zugewiesen"** die Aufgaben an, die dir Kolleginnen und Kollegen zugewiesen haben, solange noch welche offen sind. Jede Aufgabe verfügt über **"Akzeptieren"**, **"Als erledigt markieren"** und **"Öffnen"**. Über **"Team-Aktivität"** gelangst du zur vollständigen Ansicht im Bereich Unternehmen. Weitere Informationen findest du unter [Unternehmen und dein Team](team.md).

## Was diese Liste nicht ist

Nichts auf dieser Seite führt etwas aus, sendet etwas oder startet einen Agenten. Wenn du eine Aufgabe abhakst, wird Taibu nicht angewiesen, sie auszuführen. Wenn du möchtest, dass etwas erledigt wird, beauftrage einen Agenten.

Die Liste befindet sich in deinem Projekt in der Datei `.taibu/todos.json`. Daher hat jedes Projekt eine eigene Liste.
