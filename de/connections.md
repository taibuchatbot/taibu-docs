# Verbindungen und Schlüssel

Verbinde ein Tool einmal, dann können alle Agenten, Skills, Routinen und Apps darauf zugreifen. Öffne **Einstellungen → "Verbindungen"**.

![Verbindungen](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-connections.png)

Jedes Tool zeigt **"Verbunden"** oder **"Verfügbar"** an. Mit **"Testen"** wird ein kleiner, reiner Leseaufruf ausgeführt, um die Verbindung zu überprüfen. **"Leitfaden"** öffnet die Einrichtungsanleitung.

## Drei Arten von Verbindungen

- **Tools mit API-Schlüssel** (zum Beispiel Stripe, HubSpot, QuickBooks, Meta Ads, Google Ads und in manchen Märkten Merit Aktiva, Montonio oder Pipedrive). Klicke auf **"Verbinden"**. Taibu erklärt dir, welche Schlüssel du benötigst und wo du sie findest, und führt dich durch das Hinzufügen.
- **Direktverbindungen** (zum Beispiel Notion, Slack, GitHub oder ein Browser). Klicke auf **"Verbinden"**. Taibu richtet die Verbindung Schritt für Schritt gemeinsam mit dir ein.
- **Konnektoren für das Claude-Konto** (Gmail, Google Drive, Google Calendar). Diese werden in den Konnektoreinstellungen von Claude aktiviert und funktionieren in jedem Projekt. Sie sind nur mit der Claude Code-Engine verfügbar.

Die angebotenen Tools unterscheiden sich je nach Markt, da jeweils andere Buchhaltungs- und CRM-Tools relevant sind.

Wenn du die Engine wechselst, kopiert **"Hierher kopieren"** die Verbindungen, die du bereits für die andere Engine eingerichtet hast.

## Schlüssel

Öffne **Einstellungen → "Schlüssel"**. Gib den Namen eines Schlüssels (zum Beispiel STRIPE_SECRET_KEY) und seinen Wert ein und klicke dann auf **"Hinzufügen"**. **"Anzeigen"** zeigt einen Wert an, **"Entfernen"** löscht ihn.

![Einstellungen, Schlüssel](https://raw.githubusercontent.com/taibuchatbot/taibu-docs/main/images/v2-keys.png)

**Füge niemals einen API-Schlüssel in einen Chat ein.** Taibu verweist dich stattdessen immer auf diesen Tab. Schlüssel werden für jedes Projekt in einer Klartextdatei auf deinem Gerät gespeichert und niemals im Chat angezeigt. Bewahre diesen Ordner nicht in öffentlichen Repositorys oder geteilten Laufwerken auf.

Der AssemblyAI-Schlüssel für den Sprachassistenten wird unter **Einstellungen → Anpassen → "Sprachassistent"** verwaltet.
