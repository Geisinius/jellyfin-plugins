<h1 align="center">JellyBall &amp; JellyTok</h1>
<p align="center"><strong>Deutsch</strong> · <a href="README.md">English</a><br>
<a href="#installation">Installation</a> · <a href="#jellyball">JellyBall</a> · <a href="#jellytok">JellyTok</a> · <a href="#updates">Updates</a> · <a href="#hilfe">Hilfe</a></p>

![JellyBall: Bibliothek erkunden. JellyTok: Videos im Wechsel sehen.](assets/jellyplugins.svg)

**Was schaue ich heute?** Mit [JellyBall](#jellyball) stöberst du in deiner eigenen Sammlung. Auf einer beweglichen Posterwand liegen Filme und Staffeln mit ähnlichen Eigenschaften beieinander.

**Mehrere Sachen angefangen?** Mit [JellyTok](#jellytok) wechselst du zwischen zwei bis fünf Videos. Jedes läuft beim Zurückwechseln an seiner eigenen Stelle weiter. Du bestimmst das Tempo oder stellst einen Timer.

## Installation

Beide Plugins funktionieren unabhängig voneinander in **Jellyfin Web**. Getestet mit **Jellyfin Server 12.4** und **[File Transformation 3.0.3.0](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation)**. Für die Einrichtung brauchst du Administratorrechte.

1. Installiere die zu deiner Serverversion passende Version von File Transformation und starte Jellyfin neu.
2. Öffne **Dashboard → Plugins → Repositories → +**. Gib `JellyPlugins` als Namen ein und kopiere diese Adresse ins URL-Feld:

   ```text
   https://raw.githubusercontent.com/Geisinius/jellyfin-plugins/main/manifest.json
   ```

3. Speichere das Repository. Wähle im Plugin-Katalog **JellyBall**, **JellyTok** oder beide und klicke jeweils auf **Installieren**.
4. Starte Jellyfin neu. Lade die Startseite im Browser mit <kbd>Strg</kbd> + <kbd>F5</kbd> neu. Die Einträge erscheinen bei den Favoriten oder im Seitenmenü.

## JellyBall

Öffne **JellyBall** und ziehe die Wand in eine beliebige Richtung. Wenn du etwa Lust auf einen Film aus den 90ern hast, wähle **Jahrzehnt** und erkunde die Nachbarschaft eines passenden Posters. Mit **Posterfarbe** findest du auch Titel wieder, von denen du nur noch das Cover im Kopf hast.

| Aktion | Bedienung |
|---|---|
| Stöbern | Ziehen und loslassen oder eine Pfeiltaste halten. Das mittlere Poster ist ausgewählt. |
| Details ansehen | Poster anklicken oder <kbd>Enter</kbd> drücken. Zurück führt wieder zur bisherigen Stelle. |
| Anordnung wechseln | Genre, Jahrzehnt, Posterfarbe, Altersfreigabe, Laufzeit oder Tags wählen. |
| Ansicht anpassen | Zoom und Krümmung bis zur flachen Ansicht einstellen. Der Browser merkt sich beides. |
| Mit Tastatur navigieren | <kbd>Esc</kbd> führt zur Themenwahl. „Zurück zu den Postern“ aktiviert das Raster wieder. |

Die Themen bestimmen die Nachbarschaft der Poster. Alle für dich freigegebenen Filme und Staffeln mit Folgen bleiben erreichbar. Jede Staffel hat ein eigenes Poster. Beim Öffnen startest du an einer zufälligen Stelle. Die Anordnung kann sich bei Änderungen der Bibliothek und zum Wochenwechsel ändern.

## JellyTok

1. Klicke auf **+** auf einer Film- oder Folgenkarte. Alternativ öffne **JellyTok** und nutze die Bibliothek. Auf schmalen Bildschirmen findest du das Videosymbol neben der Suche. Öffne eine Serie, um einzelne Folgen auszuwählen.
2. Wähle **zwei bis fünf** Videos. Verschiebe einen Titel mit dem Pfeil nach oben oder entferne ihn mit **×** in der Liste.
3. Klicke auf **Rotation starten** oder auf den gewünschten ersten Titel. Beim nächsten Öffnen startet eine gespeicherte Rotation direkt. Über das Listensymbol kommst du zurück zur Auswahl.

| Aktion | Bedienung |
|---|---|
| Vorheriges / nächstes Video | <kbd>↑</kbd> / <kbd>↓</kbd>, Mausrad, vertikal wischen oder die Pfeile rechts |
| Zurück- / vorspulen | <kbd>←</kbd> / <kbd>→</kbd> im aktiven Jellyfin-Player |
| Pause / weiter | Leertaste |
| Ton, Untertitel, Qualität, Vollbild | Originale Jellyfin-Bedienelemente unten |
| Automatisch wechseln | Dauer in der Liste festlegen, Uhrsymbol rechts zum Ein- und Ausschalten |
| Alle Player und den Timer schließen | Zurück-Pfeil oben links, **×** rechts oder <kbd>Esc</kbd> |

**Beispiel:** Stelle `2 Min. 15 Sek.` ein und aktiviere Autoscroll. Nach 2:15 Minuten Wiedergabe wechselt JellyTok zum nächsten Platz, nach dem letzten wieder zum ersten. Pausen und Ladezeiten zählen nicht mit. Die Dauer (0:01 bis 60:00), Auswahl und Positionen bleiben pro Server und Nutzer in diesem Browser gespeichert. Beim Öffnen ist der Timer aus.

Jeder Platz lädt einen eigenen Jellyfin-Player. Nur einer spielt. Ist die automatische Folgenwiedergabe in Jellyfin aktiv, übernimmt die nächste Folge denselben Platz. Das funktioniert unabhängig vom Timer.

## Updates

Jellyfin prüft standardmäßig beim Start und alle 24 Stunden auf Updates. Für ein sofortiges Update starte **Dashboard → Geplante Aufgaben → Plugins aktualisieren**. Warte auf den Abschluss, starte Jellyfin neu und lade die Weboberfläche neu. [Versionen und Änderungen](manifest.json)

## Hilfe

**Menüpunkt fehlt:** Prüfe unter Plugins, ob File Transformation und das gewünschte Plugin aktiv sind. Öffne die vom Server gelieferte Weboberfläche direkt im Browser. Apps mit eigener Weboberfläche, etwa auf Smart-TVs, können die Erweiterungen auslassen.

**Ein Titel fehlt:** JellyTok zeigt bis zu 50 Treffer pro Abfrage. Suche gezielt nach dem Titel. Nach Bibliotheksänderungen die Seite neu laden. JellyBall zeigt Staffeln anstelle einzelner Folgen.

**Video startet nicht oder ruckelt:** Tippe auf „Wiedergabe starten“, falls der Browser Autoplay blockiert. Probiere zunächst zwei Plätze. Auch pausierte Player können Speicher belegen und auf dem Server weiter transkodieren.

[Fehler melden](https://github.com/Geisinius/jellyfin-plugins/issues) · Bitte Plugin- und Serverversion, Browser, Gerät und Schritte zum Nachstellen angeben. Zugangsdaten und private Wiedergabelinks weglassen.
