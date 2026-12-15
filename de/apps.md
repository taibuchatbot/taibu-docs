# Apps

Taibu kann Software für dein Unternehmen erstellen: Dashboards, Berichte, Boards und kleine Portale. Du beschreibst, was du sehen möchtest. Taibu ruft die Daten aus den von dir verbundenen Tools ab, erstellt die App und legt sie auf der Apps-Seite ab.

Apps sind Teil des Tarifs Business. Öffne **Apps** unter **"Mehr"** in der Seitenleiste oder hefte den Eintrag mit einem Rechtsklick auf die Seitenleiste an.

![Die Apps-Seite](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-apps.png)

## Wie erstelle ich eine App?

Gib oben in das Feld ein, was du möchtest, zum Beispiel „Werbeausgaben neben den Leads, die tatsächlich abgeschlossen wurden“, und sende die Anfrage ab. Für diese Aufgabe wird ein neuer Agent geöffnet. Er plant die App, fragt nach den benötigten Informationen, erstellt sie und fügt sie nach Fertigstellung unter **"Deine Apps"** hinzu. Währenddessen kannst du weiterarbeiten.

## App-Vorlagen

Unter dem Feld findest du **"Ideen für dein Unternehmen"**, die anhand deines Profils, deiner Unternehmensdateien und deiner Verbindungen ausgewählt werden. Mit **"Alle 12 anzeigen"** öffnest du den gesamten Katalog: eine Zuordnung für Anfragen, ein CRM-Board, eine Rechnungsnachverfolgung, ein Dokumenten-Postfach für Kunden, Kundenberichte, ein Kampagnen-Board, eine Follow-up-Liste, Besprechungsnotizen für das CRM, ein Auftrags-Board, eine Bearbeitung für Angebotsanfragen, E-Mail-Triage und mehr.

Klicke bei einer Vorlage auf **"Starten"**. Der Agent stellt zuerst einige kurze Fragen, von denen du die meisten durch Antippen einer Antwort beantworten kannst: Was soll die App erreichen, welche Tools sollen verbunden werden, wer verwendet sie, wie oft werden die Daten aktualisiert und was darf sie niemals selbstständig tun? Anschließend zeigt der Agent den Plan an und wartet auf deine Bestätigung.

Alles, was eine App versenden oder veröffentlichen würde, landet als Entwurf unter [Freigaben](outbox.md).

## Apps öffnen und ausführen

Jede Kachel zeigt eine Live-Vorschau der App. Klicke darauf, um die App in Taibu zu öffnen.

![Eine in Taibu geöffnete App](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-app-open.png)

| Typ | Funktionsweise | Geeignet, wenn |
|---|---|---|
| **Live** | Ein kleiner lokaler Server liest die Daten bei jedem Öffnen neu ein | Die App ist für dich bestimmt und du möchtest die aktuellen Zahlen sehen |
| **Snapshot** | Eine einzelne HTML-Datei, in die die Daten eingebettet sind | Du möchtest sie an einen Kunden oder deine Steuerberatung senden |

Eine Kachel mit der Aufschrift **"Läuft nicht"** gehört zu einer Live-App mit angehaltenem Server. Beim Öffnen startet er automatisch, wenn ein Startbefehl gespeichert ist. Falls das nicht klappt, klicke auf **"Server starten"** und lies die angezeigte Fehlermeldung.

Mit **"Manuell hinzufügen"** unten kannst du eine HTML-Datei oder einen bereits von dir betriebenen Server hinzufügen, optional mit einem Startbefehl.

## Deine Apps und Team-Apps

- **"Deine Apps"** werden auf diesem Computer mit deinen Verbindungen ausgeführt. **"Nur du"** kannst sie sehen.
- **"Team-Apps"** werden live mit deinem Team geteilt und die Daten bleiben in der Supabase deines Unternehmens. Weitere Informationen findest du unter [Team-Apps](team-apps.md).

## Wohin die Daten übertragen werden

Eine App wird auf deinem Computer ausgeführt und liest Daten aus den von dir verbundenen Tools. Es werden keine Daten zu Taibu hochgeladen. Die App besteht aus mehreren Dateien in deinem Projekt, die du öffnen, bearbeiten oder löschen kannst.
