# Routinen und Briefings

Eine Routine ist eine Aufgabe, die nach einem Zeitplan ausgeführt wird, auch während du etwas anderes erledigst: ein Morgenbriefing um 08:00, eine wöchentliche Prüfung oder eine Überprüfung am Freitag, was du gelernt hast.

Öffne **Routinen** unter **„Mehr“** in der Seitenleiste. Du kannst sie auch mit einem Rechtsklick auf die Seitenleiste anheften. Auf der Startseite werden ebenfalls deine Routinen und die neuesten Briefings angezeigt.

![Die Seite „Routinen“](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-routines.png)

## Wie füge ich eine Routine hinzu?

Klicke auf **„Routine hinzufügen“** oder **„Hinzufügen“**. Wähle dann eine Vorlage aus oder erstelle deine eigene Routine:

| Vorlage | Ausführung |
|---|---|
| Morgenbriefing | Täglich 08:00 |
| Wöchentliche Prüfung | Montags 09:00 |
| Unbeantwortete Leads | Täglich 09:00 |
| Mitbewerber beobachten | Montags 08:00 |
| Monatsbericht | Am 1. jedes Monats, 08:30 |
| Jahresrückblick | 5. Januar, 09:00 |
| Abendjournal | Täglich 18:00 |
| Erinnerungen aufräumen | Sonntags 20:00 |
| Meinen Schreibstil lernen | Freitags 16:00 |

Gib einen Namen ein und lege fest, was wann erledigt werden soll. Lass das Nachholen aktiviert, damit ein Durchlauf, der bei geschlossener App verpasst wurde, einmalig ausgeführt wird, wenn du die App öffnest.

## Auswählen, wann die Routine ausgeführt wird

Wähle unter **„Zeitplan“** aus, wie oft die Routine ausgeführt werden soll:

- **„Täglich“**, **„Montag bis Freitag“**, **„Wochenenden“** oder **„Tage wählen“** für die von dir ausgewählten Wochentage.
- **„Monatlich“**: an einem Tag des Monats von 1 bis 31 oder am **„Letzten Tag im Monat“**.
- **„Jährlich“**: in einem Monat und an einem Tag, zum Beispiel am 5. Januar.

Lege dann die Uhrzeit fest. Die Uhrzeiten richten sich nach der Uhr deines Computers. Wenn ein Monat den von dir gewählten Tag nicht hat, etwa den 31. im April oder den 30. im Februar, wird die Routine stattdessen am letzten Tag dieses Monats ausgeführt. Eine jährliche Routine am 29. Februar wird in Jahren, die keine Schaltjahre sind, am 28. Februar ausgeführt. Auf der Seite einer Routine siehst du, wann sie das nächste Mal ausgeführt wird.

Du kannst auch einfach einen Agenten oder den Sprachassistenten bitten: „Erstelle mir jeden Wochentag um 08:30 ein Briefing zu neuen Leads“ oder „Erstelle am 1. jedes Monats meinen Monatsbericht“. Die Routine wird hinzugefügt und du erfährst, wann sie ausgeführt wird.

## So funktioniert die Zeitplanung

**Routinen werden nur ausgeführt, während Taibu geöffnet ist**, und zwar auf deinem eigenen Computer nach dessen lokaler Uhrzeit. In der Cloud wird nichts ausgeführt.

- Beim Nachholen wird nur der letzte verpasste Zeitpunkt ausgeführt, niemals der gesamte Rückstand. Eine monatliche Routine, die drei Monate lang verpasst wurde, wird beim Öffnen von Taibu einmal ausgeführt, nicht dreimal.
- Projektübergreifend wird immer nur eine Routine gleichzeitig ausgeführt.
- Routinen werden für jedes Projekt in deiner Liste ausgeführt, nicht nur für das gerade geöffnete.

## Was eine Routine tun darf

Routinen versenden niemals selbstständig etwas. Während eines Durchlaufs ist der Zugriff auf alle externen Systeme schreibgeschützt: Es werden keine E-Mails oder Beiträge versendet und keine Käufe getätigt. Alles, was versendet werden muss, wird als Entwurf unter [Freigaben](outbox.md) abgelegt und im Briefing erwähnt.

Eine Routine gewinnt mit der Zeit an Vertrauen. Solange sie neu ist, werden ihre Durchläufe mit den tatsächlich ausgeführten Aktionen abgeglichen und warten unter **„Routinenläufe zur Prüfung“** in den Freigaben.

## Briefings

Ein Briefing ist das Ergebnis einer Routine. Ungelesene Briefings werden auf der Startseite und auf der Seite „Routinen“ gekennzeichnet. Klicke auf ein Briefing, um es zu lesen.

![Ein geöffnetes Briefing](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-brief.png)

Jede Routine bietet die Optionen **„Frühere Läufe“**, **„Jetzt ausführen“** und **„In einem Fenster öffnen“**. Mit **„Diesen Durchlauf löschen“** oder **„Alle löschen“** entfernst du alte Durchläufe aus der Liste.

## Routinen mit deinem Team teilen

In einem Team kann der Administrator eine Routine teilen. Kollegen sehen sie unter **„Von“** mit dem Namen deines Teams und wählen **„Einschalten“**, um sie auf ihrem Computer auszuführen. Weitere Informationen findest du unter [Unternehmen und dein Team](team.md).
