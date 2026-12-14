# Agenten und Chat

Ein Agent ist ein KI-Helfer mit einer bestimmten Rolle, zum Beispiel Texter, Rechercheur oder Buchhalter. Jeder Agent hat einen eigenen Chat, ein eigenes System und Modell sowie eigene Berechtigungen. Weise verschiedenen Agenten unterschiedliche Aufgaben zu, damit jeder bei seiner Aufgabe bleibt.

## Die Seite „Agenten“

Öffne in der Seitenleiste **Agenten**. Links werden deine Agenten mit ihrem Status (**"Arbeiten"**, **"Wartet auf dein OK"**, **"Fertig"**, **"Inaktiv"**) und Modell angezeigt. Rechts siehst du den Chat des ausgewählten Agenten. Eine erhobene Hand neben einem Agenten, auf seinem Tab in der Titelleiste und im [Schnellzugriff](quick-access.md) bedeutet, dass er auf deine Freigabe oder Antwort wartet.

![Die Seite „Agenten“ mit einem leitenden Agenten und seinen Helfern](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-agents.png)

**Wie starte ich einen neuen Agenten?** Klicke auf **+** (**"Neuer Agent oder neues Team"**) und wähle:

- **"Agent"**: eine eigenständige Rolle.
- **"Agententeam"**: ein leitender Agent, der Aufgaben an Helfer weitergibt.

Benenne ihn nach seiner Rolle. Unter **"KI-Anbieter"** und **"Modell"** berücksichtigt **"Automatisch: Taibu wählt aus"** den Namen und die Aufgabe des Agenten und wählt aus den Systemen aus, bei denen du auf diesem Computer angemeldet bist. Du kannst auch einfach einen Agenten im Chat bitten, einen Helfer für dich einzurichten.

**Weitere Möglichkeiten** findest du im Menü **"Weitere Aktionen"** (…) eines Agenten in der Liste: **"Umbenennen"**, **"Agent Einstellungen"**, **"Diesen Agenten teilen"** mit deinem Team und **"Entfernen"**. Beim Entfernen wirst du gefragt: **"Archivieren oder endgültig löschen?"**. Mit **"Archivieren"** bleiben Chat und Einstellungen erhalten, sodass du den Agenten später wiederherstellen kannst. **"Löschen"** entfernt ihn endgültig.

Wenn du zu einem anderen Agenten oder einer anderen Seite wechselst, arbeitet der Agent weiter. Seine Antwort wartet auf dich. Ein Punkt auf seinem Tab zeigt an, dass er fertig ist.

## Agententeams und leitende Agenten

Ein leitender Agent kann vollständige Aufgaben an seine Helfer weitergeben, auf deren Antworten warten und die Ergebnisse zusammenführen. Jeder Helfer wird als eigener Agent angezeigt und du kannst seinen Chat jederzeit öffnen.

- **Ziehe einen Agenten auf einen anderen** in der Liste, um ihn zu dessen Helfer zu machen. Lege ihn im leeren Bereich ab, damit er wieder eigenständig arbeitet.
- Das Teamdiagramm, das Verzweigungssymbol oben in der Liste, zeigt, wer wen leitet. Klicke auf einen Agenten, um ihn zu bearbeiten, ziehe ihn, um seinen leitenden Agenten zu ändern, oder klicke auf **+**, um einen Helfer hinzuzufügen.
- In der Titelleiste fasst der Tab eines leitenden Agenten seine Helfer zu einer kleinen Anzahl zusammen.

## Das Nachrichtenfeld

Gib deine Nachricht ein und drücke Enter. Mit Shift+Enter fügst du eine neue Zeile ein.

![Das Nachrichtenfeld mit einem Anhang und der Modusauswahl](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-composer.png)

| Steuerelement | Funktion |
|---|---|
| **Büroklammer** | **"Dateien anhängen oder ein Tool verbinden"**. Du kannst Dateien auch auf den Chat ziehen. |
| **Modusauswahl** | Die Berechtigungen des Agenten: **"Zuerst planen"**, **"Nur Dateiänderungen"** oder **"Vollautomatisch"**. |
| **Modell** | Das Modell, das dieser Agent verwendet. |
| **Mikrofon** | Diktierfunktion. Sprache wird auf diesem Computer in Text umgewandelt und verlässt ihn nie. Weitere Informationen findest du unter [Sprach- und Bildschirmsteuerung](voice-assistant.md). |
| **Senden / Stoppen** | Sende die Nachricht oder stoppe den laufenden Vorgang. |

Wenn du etwas eingibst, während der Agent arbeitet, wartet deine Nachricht in einer **"Warteschlange"**. Sie wird gesendet, sobald der Agent fertig ist. Bis dahin kannst du sie ändern, neu anordnen oder entfernen.

Wenn du **/** eingibst, werden Befehle geöffnet: /clear, /compact, /help, /model, /status. Skills lassen sich ebenfalls als Slash-Befehle starten, zum Beispiel /roast.

## Berechtigungen

| Modus | Was der Agent tun darf |
|---|---|
| **"Zuerst planen"** | Erstellt einen Plan, nimmt keine Änderungen vor und führt keine Befehle aus. |
| **"Nur Dateiänderungen"** | Bearbeitet Dateien im Projekt, führt aber keine Befehle aus. Neue Agenten starten in diesem Modus. |
| **"Vollautomatisch"** | Bearbeitet Dateien und führt Befehle aus, ohne nachzufragen. |

In jedem Modus gelten grundlegende Sicherheitsvorgaben: Taibu verweigert Befehle wie das Löschen deines Laufwerks, `sudo` oder das erzwungene Überschreiben des git-Verlaufs. Weitere Informationen findest du unter [Sicherheit](security.md).

## Pläne und Auswahlmöglichkeiten

Wenn bei einer Aufgabe Dateien geändert, Code ausgeführt oder etwas gesendet wird, zeigt der Agent zuerst eine Karte **"Vorgeschlagener Plan"** an. Mit **"Plan freigeben"** kann er fortfahren. Mit **"Anpassen"** kannst du angeben, was geändert werden soll. Ohne dein OK wird nichts ausgeführt. Nach einem Planungsdurchgang im Modus "Zuerst planen" führt **"Plan ausführen"** den Plan aus.

Wenn der Agent eine Entscheidung benötigt, zeigt er Schaltflächen mit Auswahlmöglichkeiten an. Klicke auf eine davon, statt eine Antwort einzugeben.

![Eine Plankarte und Schaltflächen mit Auswahlmöglichkeiten](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-chat-plan.png)

Entwürfe des Agenten werden über dem Nachrichtenfeld als **"Braucht dein OK"** mit **"Freigeben"** und **"Nicht jetzt"** angezeigt und warten unter [Freigaben](outbox.md).

## Antworten lesen

- **Schrittkarten** zeigen, was der Agent getan hat, zum Beispiel eine Datei bearbeitet oder einen Befehl ausgeführt. Dateinamen sind anklickbar.
- **"{n} Hintergrundschritte"** blendet routinemäßige Arbeiten ein. Klicke darauf, um sie auszuklappen. Aktiviere die technischen Details unter **Einstellungen → Anpassen**, um jeden Schritt zu sehen.
- **Diagramme und Tabellen** nutzen die gesamte Breite des Chats. Codeblöcke haben eine Schaltfläche zum Kopieren.
- **Bilder**, die ein Agent aufnimmt oder öffnet, zum Beispiel einen Screenshot einer Website oder eine Bilddatei, werden unter dem Schritt angezeigt. Klicke darauf, um sie in voller Größe zu öffnen.

## Agenteneinstellungen

Öffne in der Agentenliste **"Weitere Aktionen"** → **"Agent Einstellungen"**, um den Namen, die Aufgabe, den KI-Anbieter und das Modell des Agenten zu ändern.

![Agenteneinstellungen](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-agent-settings.png)

## Vorschläge neben dem Chat

Wenn Taibu eine Möglichkeit erkennt, dir Arbeit abzunehmen, erscheint neben dem Chat unter **"Taibu schlägt vor"** eine Karte: als Routine einrichten, eine App entwickeln, stattdessen ein Skript schreiben, einen Skill erstellen, ein Tool verbinden oder eine Präferenz speichern. Wenn du auf die Karte klickst, wird die Anfrage in das Nachrichtenfeld eingefügt und du kannst sie senden. Nichts wird von selbst ausgeführt. Mit **"Nicht jetzt"** werden Vorschläge dieser Art eine Woche lang ausgeblendet. Deaktiviere Vorschläge unter **Einstellungen → Anpassen → "Vorschläge"**.

## Nebeneinander

Die alte geteilte Ansicht mit zwei Chats nebeneinander gibt es nicht mehr. Verwende den [Schnellzugriff](quick-access.md), wenn du mit einem Agenten sprechen möchtest, während du eine andere Seite ansiehst.

## Stoppen und neu beginnen

**Stoppen** unterbricht den aktuellen Durchgang und behält alles bei, was bereits geschrieben wurde. Mit **/clear** beginnst du die Unterhaltung neu. Deine Dateien bleiben unverändert.
