![JellyBall – Bibliothek erkunden · JellyTok – Videos im Wechsel sehen](assets/jellyplugins.svg)

<p align="center">
  <strong>Zwei Plugins für Jellyfin Web</strong> · Ein gemeinsamer Katalog<br>
  <a href="#installation">Installation</a> · <a href="#bedienung">Bedienung</a> · <a href="#updates">Updates</a> · <a href="https://github.com/Geisinius/jellyfin-plugins/issues">Fehler melden</a>
</p>

## Installation

Getestet mit **Jellyfin Server 12.4** und **[File Transformation 3.0.3.0](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation)**. Beide Plugins lassen sich einzeln oder zusammen installieren.

1. Installiere File Transformation passend zu deiner Serverversion und starte Jellyfin neu.
2. Öffne **Dashboard → Plugins → Repositories → +**. Gib als Namen `JellyPlugins` ein und kopiere diese Adresse ins URL-Feld:

```text
https://raw.githubusercontent.com/Geisinius/jellyfin-plugins/main/manifest.json
```

3. Speichere das Repository. Wähle im **Plugin-Katalog** JellyBall oder JellyTok aus und klicke auf **Installieren**.
4. Starte Jellyfin neu. Lade die Startseite im Browser mit <kbd>Strg</kbd> + <kbd>F5</kbd> neu.

## Bedienung

### JellyBall

Auf der gewölbten Posterwand stehen Filme und Staffeln nebeneinander. Wähle **Genre, Jahrzehnt, Posterfarbe, Altersfreigabe, Laufzeit oder Tags** und ziehe die Wand in eine beliebige Richtung. Zoom und Krümmung kannst du bis zur flachen Ansicht einstellen.

| Aktion | Steuerung |
|---|---|
| Poster durchstöbern | Ziehen oder Pfeiltasten |
| Details öffnen | Poster anklicken oder <kbd>Enter</kbd> |
| Zur bisherigen Position zurückkehren | Zurück-Pfeil |

### JellyTok

Wähle über **+** auf den Postern oder in der Suche zwei bis fünf Videos aus. Jeder Platz hat einen eigenen Jellyfin-Player. Beim Wechsel pausiert das bisherige Video. Die nächste Folge übernimmt denselben Platz, wenn die automatische Folgenwiedergabe aktiviert ist.

| Aktion | Steuerung |
|---|---|
| Video wechseln | Mausrad, vertikal wischen oder Pfeiltasten |
| Rotation bearbeiten | Listensymbol rechts |
| Autoscroll ein- oder ausschalten | Uhrsymbol rechts · beim Öffnen aus |
| Zeit pro Video einstellen | Minuten und Sekunden eingeben (0:01 bis 60:00). Der Browser merkt sich die Dauer pro Benutzer. |
| Alle Player und den Timer schließen | Zurück-Pfeil oben links, **×** rechts oder <kbd>Esc</kbd> |

## Updates

Jellyfin prüft standardmäßig beim Start und alle 24 Stunden auf neue Versionen. Für ein sofortiges Update starte unter **Dashboard → Geplante Aufgaben** die Aufgabe **Plugins aktualisieren**. Warte, bis sie fertig ist, und starte den Server neu.

[Versionen und Änderungen im Katalog ansehen](manifest.json)

<details>
<summary><strong>Ich habe die DLLs bisher von Hand installiert.</strong></summary>

Bei manuell kopierten Plugins kann die automatische Aktualisierung ausgeschaltet sein. Sichere die Konfiguration und stoppe den Server. Verschiebe die manuell angelegten Ordner von JellyBall oder JellyTok aus dem Plugin-Verzeichnis. Behalte File Transformation. Starte Jellyfin, installiere die gewünschten Plugins aus dem Katalog und starte den Server erneut.

</details>

<details>
<summary><strong>Die Menüpunkte fehlen nach der Installation.</strong></summary>

Öffne die Weboberfläche direkt im Browser über deinen Jellyfin-Server. Prüfe, ob File Transformation und die gewünschten Plugins aktiv sind. Lade die Seite nach dem Serverneustart ohne Cache neu. Apps mit eigener eingebauter Weboberfläche übernehmen die Erweiterungen des Servers unter Umständen nicht.

</details>
