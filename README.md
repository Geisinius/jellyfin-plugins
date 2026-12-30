<h1 align="center">JellyBall &amp; JellyTok</h1>
<p align="center"><strong>English</strong> · <a href="README.de.md">Deutsch</a><br>
<a href="#installation">Installation</a> · <a href="#jellyball">JellyBall</a> · <a href="#jellytok">JellyTok</a> · <a href="#updates">Updates</a> · <a href="#help">Help</a></p>

![JellyBall: Explore your library. JellyTok: Switch between videos.](assets/jellyplugins.en.svg)

**Looking for something to watch?** [JellyBall](#jellyball) turns your library into a wall of posters you can move in any direction. Movies and TV seasons with similar characteristics appear near each other.

**Already watching several things?** [JellyTok](#jellytok) keeps two to five videos ready. Switch between them at your own pace or set a timer. Each video resumes where you left it.

## Installation

Install either plugin or both in **Jellyfin Web**. Tested with **Jellyfin Server 12.4** and **[File Transformation 3.0.3.0](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation)**. You need administrator access for setup. The plugins currently use German labels.

1. Install the version of File Transformation that matches your server and restart Jellyfin.
2. Open **Dashboard → Plugins → Repositories → +**. Enter `JellyPlugins` as the name and paste this URL:

   ```text
   https://raw.githubusercontent.com/Geisinius/jellyfin-plugins/main/manifest.json
   ```

3. Save the repository. Select **JellyBall**, **JellyTok**, or both in the plugin catalog and click **Install** for each.
4. Restart Jellyfin. Reload the home page with <kbd>Ctrl</kbd> + <kbd>F5</kbd>. Look next to Favorites or in the side menu.

## JellyBall

Open **JellyBall** and drag the wall in any direction. In the mood for a 1990s movie? Choose **Jahrzehnt** (decade) and explore the posters around a familiar title. If all you remember is the cover, try **Posterfarbe** (poster color).

| Action | Controls |
|---|---|
| Browse | Drag and release or hold an arrow key. The center poster is selected. |
| View details | Click a poster or press <kbd>Enter</kbd>. Go back to return to the same spot. |
| Change layout | Choose genre, decade, poster color, age rating, runtime, or tags. |
| Adjust the view | Zoom in or out and adjust the curve all the way to flat. Your browser remembers both settings. |
| Navigate by keyboard | <kbd>Esc</kbd> moves focus to the theme controls. Choose “Zurück zu den Postern” to return to the wall. |

Each theme changes which posters appear together. All movies and seasons with episodes available to your account remain accessible. Each season has its own poster. You start at a random spot. The layout can change weekly and when your library changes.

## JellyTok

1. Click **+** on a movie or episode card, or open **JellyTok** and search its library. On narrow screens, look for the video icon next to Search. Open a series to pick individual episodes.
2. Choose **two to five** videos. Move a title up with the arrow or remove it with **×** in the list.
3. Click **Rotation starten** or select the title you want to play first. Next time, your saved rotation opens directly in the player. Use the list icon to edit it.

| Action | Controls |
|---|---|
| Previous / next video | <kbd>↑</kbd> / <kbd>↓</kbd>, mouse wheel, vertical swipe, or the arrows on the right |
| Seek backward / forward | <kbd>←</kbd> / <kbd>→</kbd> in the active Jellyfin player |
| Pause / resume | Space |
| Audio, subtitles, quality, fullscreen | Jellyfin’s own controls at the bottom |
| Switch automatically | Set the interval in the list. Toggle the clock on the right. |
| Close all players and stop the timer | Back arrow at the top left, **×** on the right, or <kbd>Esc</kbd> |

**Example:** Enter `2 Min. 15 Sek.` and enable Autoscroll. After 2:15 of playback, JellyTok switches to the next slot, wrapping back to the first after the last. Pausing and buffering stop the countdown. Your browser remembers the interval (0:01 to 60:00), selection, and positions separately for each server and user. The timer starts off each time you open JellyTok.

Each slot loads a separate Jellyfin player. Only one plays at a time. If you enable automatic episode playback in Jellyfin, the next episode takes over the same slot independently of the timer.

## Updates

By default, Jellyfin checks at startup and every 24 hours. To update now, run **Dashboard → Scheduled Tasks → Update Plugins**. Wait for the task to finish, restart Jellyfin, and reload the web page. [Versions and release notes](manifest.json)

## Help

**Missing menu entry?** Check that File Transformation and the plugin are active. Open the web interface served by your Jellyfin server directly in a browser. Apps that bundle their own web client, including some smart TV apps, may omit these extensions.

**Missing title?** JellyTok shows up to 50 results per query. Search for a specific title. Reload the page after library changes. JellyBall shows seasons instead of individual episodes.

**Playback won’t start or stutters?** Tap “Wiedergabe starten” if your browser blocks autoplay. Try two slots first. Paused players can still use memory and keep server transcoding jobs running.

[Report a problem](https://github.com/Geisinius/jellyfin-plugins/issues) · Include plugin and server versions, browser, device, and steps to reproduce. Leave out credentials and private playback URLs.
