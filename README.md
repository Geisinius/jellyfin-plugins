# JellyBall und JellyTok für Jellyfin

Ein gemeinsamer Plugin-Katalog für **Jellyfin Server 12.4** und die vom Server ausgelieferte Weboberfläche.

| Plugin | Funktion |
|---|---|
| JellyBall | Filme und Staffeln auf einer gewölbten Posterwand nach Themen entdecken. |
| JellyTok | Zwischen zwei bis fünf vorgeladenen Originalplayern wechseln, per Scrollen, Wischen, Pfeiltaste oder Timer. |

## Einrichten

1. [File Transformation](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation) für die passende Serverversion installieren. Getestet mit 3.0.3.0.
2. Unter **Dashboard → Plugins → Repositories → +** den Namen `JellyPlugins` und diese URL eintragen:

   ```text
   https://raw.githubusercontent.com/Geisinius/jellyfin-plugins/main/manifest.json
   ```

3. Im Plugin-Katalog **JellyBall** und/oder **JellyTok** installieren. Jellyfin neu starten, danach die Weboberfläche mit Strg+F5 neu laden.

**Umstieg von manuell kopierten DLLs:** Vorher die Konfiguration sichern. Bei gestopptem Server nur die manuell angelegten Ordner der beiden Plugins aus dem Plugin-Verzeichnis verschieben. Server starten, aus dem Katalog installieren und neu starten. File Transformation behalten.

**Updates:** Jellyfin prüft standardmäßig beim Start und alle 24 Stunden. „Plugins aktualisieren“ unter den geplanten Aufgaben kann auch direkt gestartet werden. Ein heruntergeladenes Update wird beim nächsten Serverstart geladen. Native Apps mit eigener Weboberfläche unterstützen diese Web-Erweiterungen nicht automatisch.
