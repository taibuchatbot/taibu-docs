# Fehlerbehebung

Frag zuerst einen beliebigen Agenten. Er kann diese Hilfeseiten lesen und weiß oft, was zu tun ist. Wenn du nicht weiterkommst, schreib an hello@taibu.eu.

## Die Engine

**"Claude ist nicht installiert" oder "Du bist nicht bei Claude angemeldet"**
Klicke auf den Hinweis und folge der Anmeldehilfe. Wenn es nach der Installation weiterhin nicht funktioniert, starte Taibu neu, damit das neue Programm erkannt wird.

**Deine Anmeldung ist abgelaufen**
Das ist nach einer längeren Pause, einer Passwortänderung oder einer Abmeldung an anderer Stelle normal. Öffne **Einstellungen → Allgemein → "Anmeldung"**, melde dich im Browser erneut an und arbeite weiter.

**Codex meldet, dass ein Modell "bei der Verwendung von Codex mit einem ChatGPT-Konto nicht unterstützt wird"**
Die Codex-Version auf deinem Computer ist älter als die Modellliste. Taibu bietet **"Neueste Codex-Version installieren"** an. Klicke darauf und versuche es erneut.

**Eine Nachricht lädt ständig oder stoppt ohne Ergebnis**
Klicke auf Stopp und sende sie erneut. Wenn das Problem weiterhin auftritt, gib /clear ein, um eine neue Sitzung zu starten. Deine Dateien und gespeicherten Informationen bleiben erhalten.

**"Diese Sitzung wurde beendet"**
Das passiert normalerweise nach einem Wechsel der Engine. Sende deine Nachricht erneut.

## Seiten und Schaltflächen

**Ich finde Apps oder Routinen nicht in der Leiste**
Du findest sie unter **"Mehr"** (…). Klicke mit der rechten Maustaste auf die Leiste und verwende **"In der Leiste anzeigen"**, um sie anzuheften.

**Die Sprachschaltflächen fehlen**
Der Sprachassistent benötigt deinen AssemblyAI-Schlüssel. Füge ihn unter **Einstellungen → Anpassen → "Sprachassistent"** hinzu. Weitere Informationen findest du unter [Sprach- und Bildschirmsteuerung](voice-assistant.md).

**Apps oder Team-Funktionen sind gesperrt**
Sie sind Teil des Team-Abos. Weitere Informationen findest du unter [Lizenz und Abrechnung](licence.md).

**Eine App ist leer**
Ihr Server läuft nicht. Öffne die App erneut über Apps oder bitte den Agenten, der sie erstellt hat, sie zu starten.

## Lizenz

**"Diese Lizenz wird bereits auf der maximalen Anzahl von Computern verwendet"**
Entferne unter **Einstellungen → Lizenz → "Deine Geräte"** einen Computer, den du nicht mehr verwendest, und klicke dann auf **"Erneut prüfen"**. Wenn du derzeit keine weiteren Geräte entfernen kannst, wende dich an deinen Admin.

**"Dieser Lizenzschlüssel wurde zurückgesetzt"**
Ein Admin hat einen neuen Schlüssel erstellt. Bitte um den neuen Schlüssel und gib ihn ein. Deine Dateien bleiben unverändert.

## Routinen und Team

**Eine Routine wurde nicht ausgeführt**
Taibu muss geöffnet sein, damit Routinen ausgeführt werden. Prüfe, ob die Routine eingeschaltet ist, und lies die Informationen zur letzten Ausführung. Wenn dort steht, dass du abgemeldet warst, melde dich erneut an.

**Die Team-Synchronisierung funktioniert nicht**
Öffne **Unternehmen → "Team-Einstellungen"** und lies die Meldung oben. **"Das Supabase deines Unternehmens ist derzeit nicht erreichbar"** verschwindet normalerweise von selbst. Taibu versucht es weiterhin.

**Ein Ordner kann nicht freigegeben werden**
Im Dialogfeld steht der Grund: Der Ordner ist zu groß, persönlich oder temporär, wurde bereits innerhalb eines anderen Ordners freigegeben oder enthält die Einstellungen von Taibu. Weitere Informationen findest du unter [Freigegebene Ordner](shared-folders.md).

**Ein lokales Modell ist sehr langsam**
Das ist auf gewöhnlicher Hardware zu erwarten. Verwende Claude Code oder Codex für anspruchsvolle Aufgaben.

## Deine Daten und Sicherungen

Alle Daten befinden sich in deinem Projektordner. Auf einem Taibu-Server wird nichts gespeichert. Kopiere für eine Sicherung den Projektordner oder verwende **"Exportieren (zip)"** in der Projektauswahl. Wenn du auf einen neuen Computer wechselst, installiere und aktiviere Taibu und wähle anschließend **"Importieren (zip)…"**.

Welche Daten deinen Computer verlassen, erfährst du unter [Sicherheit](security.md).
