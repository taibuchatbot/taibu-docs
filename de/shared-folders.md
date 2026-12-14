# Geteilte Ordner

Teile einen ganzen Projektordner mit deinem Team, zum Beispiel `website/` oder `marketing/ads/`. Er wird im Projekt aller Teammitglieder an derselben Stelle abgelegt und bleibt synchronisiert.

Die Ordnerfreigabe funktioniert für Teams, die eine eigene Supabase des Unternehmens verwenden. Nur die Teamleitung kann Ordner freigeben.

## Wie gebe ich einen Ordner frei?

1. Öffne den Bereich [Dateien](files.md).
2. Klicke mit der rechten Maustaste auf den Ordner und wähle **"Mit dem Team teilen…"**.
3. Wähle unter **"Wer es erhält"** alle Personen, bestimmte Gruppen oder einzelne Personen aus.
4. Wähle unter **"Was sie tun dürfen"** entweder **"Darf verwenden"** oder **"Darf bearbeiten"**.
5. Klicke auf **"Teilen"**.

![Einen Ordner über den Bereich „Dateien“ freigeben](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-share-folder.png)

Wenn Taibu bei deinen Teammitgliedern geöffnet ist, erhalten sie den Ordner innerhalb einer Minute, andernfalls bei der nächsten Synchronisierung. Um später zu ändern, wer den Ordner hat, klicke erneut mit der rechten Maustaste darauf und wähle **"Ändern, wer diesen Ordner hat…"**.

Alle geteilten Ordner werden unter **Unternehmen → "Team-Einstellungen" → "Geteilte Ordner"** aufgeführt. Dort siehst du, wer den jeweiligen Ordner hat und wann er zuletzt synchronisiert wurde.

## Darf verwenden und Darf bearbeiten

- **"Darf verwenden"**: Der Ordner ist in Taibu für diese Personen schreibgeschützt. Er wird mit **"Schreibgeschützt"** und dem Namen der Person angezeigt, die ihn freigegeben hat. Dort vorgenommene Änderungen werden nicht an das Team übertragen.
- **"Darf bearbeiten"**: Änderungen werden an alle Personen übertragen, die den Ordner haben.

## Was ausgeschlossen wird

Damit ein Ordner klein bleibt und sicher geteilt werden kann, schließt Taibu Folgendes aus:

- Build-Ausgaben, Caches und Protokolle, zum Beispiel `node_modules`, `dist`, `build`, `.git`, `*.log`
- lokale Geheimnisse, also `.env`-Dateien, Schlüssel und Zertifikate
- Videos, Archive und alle Dateien über 5 MB

Um weitere Inhalte auszuschließen, lege im Stammverzeichnis des Ordners eine Datei namens `.taibuignore` an. Trage pro Zeile einen Namen oder ein Muster ein, zum Beispiel `drafts/` oder `*.psd`.

## Beschränkungen

- Maximal 2000 Dateien und insgesamt 25 MB. Ab 500 Dateien oder 10 MB zeigt Taibu eine Warnung an, da bei jeder Änderung der gesamte Ordner erneut an alle Personen gesendet wird, die ihn haben.
- Einige Ordner können nicht geteilt werden: dein Speicher und `context/`, da sie persönlich sind, `scratch/`, da er temporär ist, die Einstellungen und Schlüssel von Taibu sowie Ordner, die bereits über eine eigene Freigabe verfügen, etwa Skills, Unternehmenswissen, Teamdateien und Team-Apps.
- Ein Ordner innerhalb eines bereits geteilten Ordners oder ein Ordner, der einen geteilten Ordner enthält, kann nicht separat geteilt werden.

Im Dialog wird klar angegeben, warum ein Ordner nicht geteilt werden kann.

## Konflikte

Taibu lässt niemals zu, dass eine Kopie unbemerkt eine andere überschreibt. Wenn eine Datei auf deinem Computer geändert wurde und eine neuere Version vom Team eintrifft, bleibt deine Version unter dem Namen `<name>.conflict-<date>` daneben erhalten. Dasselbe passiert, wenn ein geteilter Ordner zum ersten Mal eintrifft und du bereits eine Datei mit diesem Namen hattest. Vergleiche die beiden Dateien und lösche die Datei, die du nicht benötigst.

## Wie beende ich die Freigabe?

Klicke mit der rechten Maustaste auf den Ordner und wähle **"Ändern, wer diesen Ordner hat…"** und anschließend **"Nicht mehr teilen"**. Es werden keine weiteren Aktualisierungen übertragen und alle behalten ihre vorhandene Kopie. Von den Computern der Beteiligten wird nichts gelöscht.
