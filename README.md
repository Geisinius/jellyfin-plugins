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
3. **JellyTok** always opens the list first. Click **Rotation starten** or select the title you want to play first. **Liste leeren** clears all entries and stops the timer while the current video keeps playing. The round cross in the search field clears only your search.

**Already watching an episode?** Open the video icon next to subtitles in the bottom bar. JellyTok adds the current video to your rotation. If all five slots are full, remove another title first. Choose more videos under **Hinzufügen** (Add), then switch JellyTok on in the top right. Switching it off keeps the current video playing, stops the other players and timer, and saves your rotation.

The panel opens at the bottom right during playback and in the center on the home screen. Under **Optionen** (Options), you can keep the timer and power switch in the player bar. Turn off **Beim Wechsel automatisch abspielen** to keep a paused video paused when you return to it.

| Action | Controls |
|---|---|
| Previous / next video | <kbd>↑</kbd> / <kbd>↓</kbd>, mouse wheel, vertical swipe, or the arrows on the right |
| Seek backward / forward | <kbd>←</kbd> / <kbd>→</kbd> in the active Jellyfin player |
| Pause / resume | Space |
| Audio, subtitles, quality, fullscreen | Jellyfin’s own controls at the bottom |
| Switch automatically | Under **Rotation**, type an interval or scroll over the minutes or seconds field. Turn on **Autoscroll**. |
| Close the panel | **×** or <kbd>Esc</kbd>. While editing, playback continues and the timer pauses. |
| Close all players and stop the timer | Back arrow at the top left or <kbd>Esc</kbd> with the panel closed |

**Example:** Enter `2 Min. 15 Sek.` and enable Autoscroll. After 2:15 of playback, JellyTok switches to the next slot, wrapping back to the first after the last. Pausing and buffering stop the countdown. Your browser remembers the interval (0:01 to 60:00), selection, and positions separately for each server and user. The timer starts off each time you open JellyTok.

Each slot loads a separate Jellyfin player. Only one plays at a time. If you enable automatic episode playback in Jellyfin, the next episode takes over the same slot independently of the timer.

## Updates

The [package list](manifest.json) shows the latest release of each plugin first and retains earlier releases. By default, Jellyfin checks at startup and every 24 hours.

1. Run **Dashboard → Scheduled Tasks → Update Plugins** once and wait for it to finish.
2. Restart Jellyfin. If Jellyfin downloads the package during that startup, wait for the task to finish and restart the server once more.
3. Check **Dashboard → Plugins** and the latest startup log for the version Jellyfin actually loaded. Then reload the browser with <kbd>Ctrl</kbd> + <kbd>F5</kbd>.

### Multiple JellyTok folders or missing plugin

Several version folders can coexist during an update. In a Jellyfin 12.4 test with catalog versions 0.3.2, 0.4.1 and 0.4.2, only `JellyTok_0.4.2.0` remained after restart. Before restart, more than one `meta.json` reported `Active`.

- **Missing from the dashboard:** First record folder names, `version` and `status` from each `meta.json`, and lines containing `JellyTok` or `Unable to delete` from the latest startup log. With Docker, check that the appdata directory belongs to the running container and that Jellyfin can write to and delete from the plugin directory.
- **Clean reinstall:** Stop the server. Move only the JellyTok folders to a backup location outside the entire plugin directory. Leave JellyBall, File Transformation and `configurations` untouched. Start Jellyfin, install JellyTok once from the catalog and restart. Verify the loaded version and startup log before discarding the backup.
- **Active plugin but no menu:** Check File Transformation and look for `JellyTok: Webintegration registriert` in the startup log. Open Jellyfin Web directly in a desktop browser and reload. Keep your site data to preserve your saved rotation.

## Help

**Missing menu entry?** Check that File Transformation and the plugin are active. Open the web interface served by your Jellyfin server directly in a browser. Apps that bundle their own web client, including some smart TV apps, may omit these extensions.

JellyTok is designed for Jellyfin Web in a browser. Controls are hidden on iOS/iPadOS and when JellyTok detects TV layout or an incompatible app.

**Missing title?** The initial list shows up to 20 titles. Search and episode lists show up to 50 results each. Search for a specific title. Reload the page after library changes. JellyBall shows seasons instead of individual episodes.

**Playback won’t start or stutters?** Tap “Wiedergabe starten” if your browser blocks autoplay. Try two slots first. Paused players can still use memory and keep server transcoding jobs running.

[Report a problem](https://github.com/Geisinius/jellyfin-plugins/issues) · Include plugin and server versions, browser, device, and steps to reproduce. Leave out credentials and private playback URLs.
