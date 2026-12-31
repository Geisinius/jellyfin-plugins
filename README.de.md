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
3. Über **JellyTok** öffnest du immer zuerst die Liste. Klicke auf **Rotation starten** oder auf den gewünschten ersten Titel. **Liste leeren** entfernt alle Einträge und beendet den Timer. Das aktuelle Video läuft weiter. Das runde Kreuz im Suchfeld löscht nur die Suche.

**Schon mitten in einer Folge?** Öffne das Videosymbol unten neben den Untertiteln. Der laufende Titel kommt in die Rotation. Ist sie voll, entferne zuerst einen anderen Titel. Unter **Hinzufügen** kannst du weitere Videos wählen. Schalte JellyTok oben rechts ein. Beim Ausschalten läuft das aktuelle Video weiter, die anderen Player und der Timer werden beendet. Die Auswahl bleibt gespeichert.

Das Menü öffnet sich im Player unten rechts, auf der Startseite mittig. Unter **Optionen** kannst du Timer und Schalter dauerhaft in der Playerleiste anzeigen. Deaktiviere **Beim Wechsel automatisch abspielen**, wenn ein pausierter Titel beim Zurückwechseln pausiert bleiben soll.

| Aktion | Bedienung |
|---|---|
| Vorheriges / nächstes Video | <kbd>↑</kbd> / <kbd>↓</kbd>, Mausrad, vertikal wischen oder die Pfeile rechts |
| Zurück- / vorspulen | <kbd>←</kbd> / <kbd>→</kbd> im aktiven Jellyfin-Player |
| Pause / weiter | Leertaste |
| Ton, Untertitel, Qualität, Vollbild | Originale Jellyfin-Bedienelemente unten |
| Automatisch wechseln | Unter **Rotation** die Dauer eintippen oder mit dem Mausrad über Minuten oder Sekunden ändern. **Autoscroll** einschalten. |
| Auswahl schließen | **×** oder <kbd>Esc</kbd>. Während der Bearbeitung läuft das Video weiter, der Timer wartet. |
| Alle Player und den Timer schließen | Zurück-Pfeil oben links oder <kbd>Esc</kbd> bei geschlossener Auswahl |

**Beispiel:** Stelle `2 Min. 15 Sek.` ein und aktiviere Autoscroll. Nach 2:15 Minuten Wiedergabe wechselt JellyTok zum nächsten Platz, nach dem letzten wieder zum ersten. Pausen und Ladezeiten zählen nicht mit. Die Dauer (0:01 bis 60:00), Auswahl und Positionen bleiben pro Server und Nutzer in diesem Browser gespeichert. Beim Öffnen ist der Timer aus.

Jeder Platz lädt einen eigenen Jellyfin-Player. Nur einer spielt. Ist die automatische Folgenwiedergabe in Jellyfin aktiv, übernimmt die nächste Folge denselben Platz. Das funktioniert unabhängig vom Timer.

## Updates

Die [Paketliste](manifest.json) zeigt die neueste Version jedes Plugins zuerst. Ältere Einträge sind für frühere Versionen verfügbar. Jellyfin prüft standardmäßig beim Start und alle 24 Stunden auf Updates.

1. Starte **Dashboard → Geplante Aufgaben → Plugins aktualisieren** einmal und warte auf den Abschluss.
2. Starte Jellyfin neu. Falls Jellyfin das Paket erst bei diesem Start herunterlädt, warte auf das Ende der Aufgabe und starte den Server anschließend noch einmal.
3. Kontrolliere **Dashboard → Plugins** und das aktuelle Startlog. Prüfe, welche Version tatsächlich geladen wurde. Lade dann den Browser mit <kbd>Strg</kbd> + <kbd>F5</kbd> neu.

### Mehrere JellyTok-Ordner oder Plugin verschwunden

Während eines Updates können mehrere Versionsordner vorhanden sein. Beim Test mit Jellyfin 12.4 und den drei Katalogversionen 0.3.2, 0.4.1 und 0.4.2 blieb nach dem Neustart nur `JellyTok_0.4.2.0` übrig. Vor dem Neustart war `Active` in mehreren `meta.json` gleichzeitig zu sehen.

- **JellyTok fehlt im Dashboard:** Sichere zuerst die Ordnernamen, `version` und `status` aus jeder `meta.json` sowie die Zeilen mit `JellyTok` oder `Unable to delete` aus dem letzten Startlog. Bei Docker prüfe, ob das geöffnete Appdata-Verzeichnis zum laufenden Container gehört und Jellyfin im Plugin-Ordner schreiben und löschen darf.
- **Saubere Neuinstallation:** Stoppe den Server. Verschiebe ausschließlich die JellyTok-Ordner als Sicherung aus dem gesamten Plugin-Verzeichnis heraus. Lass JellyBall, File Transformation und `configurations` unverändert. Starte Jellyfin, installiere JellyTok einmal über den Katalog und starte erneut. Prüfe Version und Startlog, bevor du die Sicherung entfernst.
- **JellyTok ist aktiv, aber das Menü fehlt:** Prüfe File Transformation und suche im Startlog nach `JellyTok: Webintegration registriert`. Öffne Jellyfin Web direkt im Desktop-Browser und lade die Seite neu. Die Rotation liegt im Browserspeicher; lösche dafür keine Websitedaten.

## Hilfe

**Menüpunkt fehlt:** Prüfe unter Plugins, ob File Transformation und das gewünschte Plugin aktiv sind. Öffne die vom Server gelieferte Weboberfläche direkt im Browser. Apps mit eigener Weboberfläche, etwa auf Smart-TVs, können die Erweiterungen auslassen.

JellyTok ist für Jellyfin Web im Browser gedacht. Bei erkanntem TV-Layout, auf iOS/iPadOS und in inkompatiblen Apps bleiben die Bedienelemente ausgeblendet.

**Ein Titel fehlt:** Die Startliste zeigt bis zu 20 Titel, Suche und Folgenliste je bis zu 50. Suche gezielt nach dem Titel. Nach Bibliotheksänderungen die Seite neu laden. JellyBall zeigt Staffeln anstelle einzelner Folgen.

**Video startet nicht oder ruckelt:** Tippe auf „Wiedergabe starten“, falls der Browser Autoplay blockiert. Probiere zunächst zwei Plätze. Auch pausierte Player können Speicher belegen und auf dem Server weiter transkodieren.

[Fehler melden](https://github.com/Geisinius/jellyfin-plugins/issues) · Bitte Plugin- und Serverversion, Browser, Gerät und Schritte zum Nachstellen angeben. Zugangsdaten und private Wiedergabelinks weglassen.
