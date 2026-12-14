# Sprachsteuerung und Bildschirmsteuerung

Sprich mit Taibu, diktiere statt zu tippen und lass Taibu Seiten für dich öffnen. Auf dieser Seite erfährst du mehr über den Sprachassistenten, die Diktierfunktion und darüber, wie Agenten die App auf deinem Bildschirm bedienen.

## Der Sprachassistent

Mit dem Sprachassistenten kannst du dich mit Taibu unterhalten: Frag, was gerade passiert, was ein Agent geantwortet hat, oder sag Taibu, was geöffnet oder erledigt werden soll. Taibu übergibt die eigentliche Arbeit an deine Agenten und sagt dir, welcher Agent sie übernimmt.

![Der Sprachassistent](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-orb.png)

Öffne ihn über die runde Sprachschaltfläche unten rechts im Fenster oder über die Schaltfläche mit der Schallwelle neben dem Nachrichtenfeld. Sag zum Beenden des Gesprächs, dass du fertig bist, oder verabschiede dich.

**Er sendet niemals etwas von sich aus.** Ein wartender Entwurf wird erst gesendet, nachdem Taibu ihn dir vorgelesen hat und du eindeutig zugestimmt hast.

## Wie aktiviere ich den Sprachassistenten?

Der Sprachassistent verwendet deinen eigenen AssemblyAI API-Schlüssel. Solange kein Schlüssel gespeichert ist, bleiben die Schaltflächen ausgeblendet. Das ist normal und kein Fehler.

1. Öffne **Einstellungen → Anpassen → "Sprachassistent"**.
2. Klicke auf **"AssemblyAI öffnen"**, registriere dich auf assemblyai.com oder melde dich an, öffne die API-Schlüssel und kopiere deinen Schlüssel.
3. Füge ihn unter **"AssemblyAI API-Schlüssel"** ein und klicke auf **"Speichern"**. Mit **"Testen"** prüfst du, ob AssemblyAI den Schlüssel akzeptiert.
4. Vergewissere dich, dass der Schalter **"Sprachassistent"** aktiviert ist.

Die Sprachschaltflächen werden sofort angezeigt. Ein Neustart ist nicht erforderlich. Unter **"Stimme"** legst du fest, wie Taibu bei Antworten klingt.

![Einstellungen des Sprachassistenten](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-voice-settings.png)

Füge den Schlüssel niemals in einen Chat ein. Er gehört ausschließlich in dieses Feld. Der Schlüssel wird mit dem Projekt gespeichert.

**Wohin werden meine Sprachdaten übertragen?** Wenn der Sprachassistent aktiviert ist, werden deine Spracheingaben und seine gesprochenen Antworten auf den EU-Servern von AssemblyAI verarbeitet. Die Verarbeitung der Inhalte erfolgt über deinen eigenen Claude-Tarif.

## Diktieren

Die Mikrofonschaltfläche im Nachrichtenfeld wandelt deine Sprache in Text um, den du vor dem Senden prüfen kannst. Dafür ist kein Schlüssel erforderlich:

- Die Diktierfunktion läuft auf diesem Computer. Bei der ersten Verwendung bittet Taibu dich, die Spracherkennung herunterzuladen. Dieser einmalige Download ist etwa 200 MB groß. Danach funktioniert sie offline und deine Sprachdaten verlassen den Computer nicht.
- Unter **Einstellungen → Anpassen → "Sprachassistent" → "Diktieren"** kannst du für die Mikrofonschaltfläche zwischen **"Dieser Computer"** und **"AssemblyAI"** wählen.

## Agenten können Inhalte für dich öffnen

Jeder Agent und auch der Sprachassistent kann ändern, was auf deinem Bildschirm angezeigt wird. Formuliere deine Anweisung einfach in deinen eigenen Worten, zum Beispiel „Öffne meine Apps“, „Zeig mir das Playbook“, „Öffne die Schlüsseleinstellungen“ oder „Wechsle zum dunklen Design“:

- eine Seite öffnen: Startseite, Agenten, Apps, Freigaben, Aufgaben, Routinen, Unternehmen, Hilfe, Einstellungen
- einen Bereich der Einstellungen oder einen Tab unter Unternehmen öffnen
- einen Agenten, eine App oder eine Datei öffnen
- den [Schnellzugriff](quick-access.md) oder den Dateibereich ein- oder ausblenden
- zwischen dem hellen und dunklen Design wechseln
- die Einführung starten
- den Dialog zum Teilen eines Ordners öffnen

Diese Funktionen dienen der Navigation und Darstellung. Sie senden oder genehmigen keine Entwürfe, löschen keine Dateien und ändern weder Schlüssel noch den sicheren Modus. Beim Öffnen einer lokalen App kann ihr gespeicherter Server starten.

## Frag Taibu, wie Taibu funktioniert

Jeder Agent kann diese Hilfeseiten lesen. Frag zum Beispiel „Wie teile ich einen Ordner mit Jakob?“ oder „Was bedeutet ‚Kann verwenden‘?“. Der Agent beantwortet deine Frage anhand der passenden Seite und nennt sie dir, damit du unter Hilfe weiterlesen kannst.
