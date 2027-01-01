# JellyShelf

![JellyShelf for Linux: the desktop app on Home (left) and the player window (right)](screenshots/linux/apps.png)

JellyShelf is an independent, third-party client for [Jellyfin](https://jellyfin.org), the self-hosted media server. It is not affiliated with the Jellyfin project. It plays the movies, shows and home videos on your own server. It runs on Linux, iPhone and iPad, and the Mac and Apple TV apps are on their way.

- **Linux**: free, with every feature included.
- **Apple**: [JellyShelf on the App Store](https://apps.apple.com/app/id6849975274), free for iPhone and iPad. The Mac and Apple TV apps are waiting for Apple's review. One optional purchase, JellyShelf Pro (US $4.99), adds downloads, Save as File, Watch Together and Find Subtitles.

JellyShelf is the video sibling of [TomeShelf](https://github.com/Tuareg0xFFFF/TomeShelf-PUB-), my app for audiobooks and podcasts. If you know one, you will find your way around the other.

JellyShelf is in active development. Work on it started in December 2026, and the first Linux release came out the same month. Each Linux release is signed, and the installer and the updater check the signature before they install anything. Automatic tests cover the shared core and each app.

What you get:

- A native app on each platform, from one code base. It is not a web page in a window.
- Your library on your device. You can browse and search it even when the server is off.
- Downloads, for watching offline. Keep Downloaded gets the next episodes of a show, and removes the ones you have watched.
- Skip Intro, and a countdown to the next episode.
- Playlists, collections and folders that play from start to end, in order or shuffled.
- A memory for your choices: each show and movie keeps the audio and the subtitles that you picked.
- Watch Together: the same video at the same time, each person on their own device.
- Remote control: cast to JellyShelf from other Jellyfin apps. It is off until you turn it on.
- Save as File: keep a video as a normal file, in any folder you like.
- For server administrators: edit the metadata, fix a wrong match and choose a better picture.

Apple TV has some of these, but not all. See [Apple TV](#apple-tv).

> For help, see [Support](SUPPORT.md). For a question or an idea, start a [discussion](https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/discussions). For what happens to your data, see [Privacy](PRIVACY.md).
>
> ❤️ JellyShelf for Linux is free. If it is useful to you, you can support its work with a tip on [PayPal](https://paypal.me/tuaregoxffff) or [Ko-fi](https://ko-fi.com/tuaregoxffff).

---

## Linux

One install gives you two programs:

- **JellyShelf** (`jellyshelf-gui`): a GPU-accelerated desktop app.
- **The daemon** (`jellyshelf-cli`): it plays the video, downloads, and keeps the library. The app starts it for you.

The app takes the keyboard and the mouse. Unlike TomeShelf, JellyShelf has no terminal app.

<table>
<tr><td align="center" width="50%"><img src="screenshots/linux/home.png" width="440" alt="Home"><br><b>Home</b></td><td align="center" width="50%"><img src="screenshots/linux/movies.png" width="440" alt="Movies"><br><b>Movies</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/series.png" width="440" alt="A show and its episodes"><br><b>A show and its episodes</b></td><td align="center" width="50%"><img src="screenshots/linux/movie.png" width="440" alt="A movie"><br><b>A movie</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/player.png" width="440" alt="The player window"><br><b>The player window</b></td><td align="center" width="50%"><img src="screenshots/linux/now-playing.png" width="440" alt="Now Playing in the app"><br><b>Now Playing in the app</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/next-episode.png" width="440" alt="The countdown to the next episode"><br><b>The countdown to the next episode</b></td><td align="center" width="50%"><img src="screenshots/linux/skip-intro.png" width="440" alt="Skip Intro"><br><b>Skip Intro</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/search.png" width="440" alt="Search"><br><b>Search</b></td><td align="center" width="50%"><img src="screenshots/linux/keep-downloaded.png" width="440" alt="Keep Downloaded"><br><b>Keep Downloaded</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/genre.png" width="440" alt="A genre"><br><b>A genre</b></td><td align="center" width="50%"><img src="screenshots/linux/playlist.png" width="440" alt="A playlist"><br><b>A playlist</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/settings-appearance.png" width="440" alt="Themes"><br><b>Themes</b></td><td align="center" width="50%"><img src="screenshots/linux/settings-updates.png" width="440" alt="Updates"><br><b>Updates</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/linux/home-light.png" width="440" alt="Light theme"><br><b>Light theme</b></td></tr>
</table>

These pictures are from versions 1.0 and 1.0.2, with a real library. The player has more controls now. The titles and the artwork belong to their owners, and the show in the Skip Intro picture is invented.

### The library

- **Sidebar**: Home, your video libraries and your playlists. Music and book libraries do not show. The server menu at the top changes to another server.
- **Home**: Continue Watching, Next Up, the latest items of each library, and Favorites.
- **Tabs**: a movie library has Movies, Collections and Genres. A show library has Shows, Next Up and Genres. A home video library has Folders, All and Genres.
- **Detail pane**: the picture, the progress, the download state and the description of the selected item. One click selects an item. A second click plays a movie or an episode, and opens a show.
- **Pages**: right-click a movie and choose Show Details for its cast and crew, chapters, tracks, versions and More Like This. A show has its seasons and episodes, and a person has all of their titles.
- **Search**: one field for movies, shows, episodes, videos, collections, genres and people. You can also find a movie or a show by its actors, its director or its year.
- **Sort**: by name, date added, release date, rating, runtime, date played or play count, in both directions. Each list remembers its order.
- **Playlists and collections**: make, change and delete them in the app. For collections, your account needs the permission.
- **Menus**: right-click an item for Mark as Played, Add to Favorites, Download, Add to Playlist and the other commands.
- **Metadata**: if you are the administrator of a server with Jellyfin 12.2 or later, the same menu also has Edit Metadata, Identify (to fix a wrong match) and Choose Picture.
- **Back and Forward**: the buttons in the header, or Alt+Left and Alt+Right. The back and forward buttons of a mouse also work, and so does a sideways swipe with two fingers on a touchpad.

### Playback

- **Player window**: the video plays in its own window, with the seek bar, the chapters, the tracks, the speed, the volume and fullscreen. The desktop app is its remote control. It has the same controls, and it also shows the queue and the story, the cast and the ratings of what you watch.
- **Original quality**: JellyShelf plays the original file. The server converts a video only when its bitrate is above your quality limit, or above a limit that the server sets for you.
- **Streaming quality**: one limit for your home network and one for the internet, from 420 kbps to 80 Mbps, or Maximum. Maximum is the default. You can also change the quality while you watch.
- **Audio and subtitles**: choose your preferred languages, and the size and the style of the subtitles. One press turns the subtitles on or off, and JellyShelf remembers that for each spoken language.
- **Find Subtitles**: search for subtitles on the internet, for a movie or an episode, and add them to your server. The server needs a subtitle provider, and your account needs the permission.
- **Skip buttons**: for intros, credits, recaps, previews and commercials. Set each one to Off, Ask or Skip automatically. Your server must have the media segments of the video.
- **Autoplay**: at the end of an episode, the next one starts after a countdown of 10 seconds. If your server knows where the credits start, the countdown runs over them, and Watch Credits stops it. Playlists, collections and folders play on in the same way. You can turn Autoplay off.
- **Seek bar previews**: a small picture of the moment under the pointer. Your server must have trickplay images.
- **Ends at**: the player shows the time at which the video will end.
- **Sleep timer**: 5, 15, 30 or 60 minutes, or the end of what you watch. It can set itself again at the next play, or when playback starts at night.
- **If a video does not play**: the app says why, and Retry goes on from the same place.

### Downloads and offline use

- **Download**: a movie, an episode, a season, a full show or a home video. You get the original file with its text subtitles. The badge on a movie or an episode starts its download, and stops it while it runs.
- **Keep Downloaded**: JellyShelf keeps the next 1, 3, 5 or 10 episodes of a show on your computer, and removes each one after you watch it.
- **Offline**: the library, the search and your downloads work with no server. Your progress, played marks and favorites go to the server when it is back.
- **Save as File**: save the original video in a folder that you choose. It is a normal file: you can copy it, move it or open it in another app.
- **Permission**: your server decides if your account can download.
- **Storage**: Settings → Storage shows the space that the downloads use, for each server.

### With your server

- **Sign-in**: with a user name and a password, or with Quick Connect. JellyShelf can find the Jellyfin servers on your local network. You can add more than one server.
- **Live updates**: when you watch something on another device, your progress, played marks and favorites change here at once. New and changed items on the server follow a little later.
- **Remote control**: other Jellyfin apps can cast to JellyShelf and control it. Turn it on for each server in Settings → Servers.
- **Watch Together**: make a group or join one, and the video plays at the same time for everybody. It uses Jellyfin's SyncPlay, so your friends can use other Jellyfin apps. Your account needs the permission.

### Themes and keys

- **Themes**: 40 built-in themes, for example JellyShelf, Tokyo Night, Catppuccin, Gruvbox, Nord and Rosé Pine. Choose a light one and a dark one, or follow the system. You can also choose an accent color, the font and the text size. Put your own theme files (JSON) in `~/.config/jellyshelf/themes/`.
- **Omarchy**: on [Omarchy](https://omarchy.org), choose Follow Omarchy. JellyShelf then changes its theme with your desktop.
- **Media keys**: the media keys and the media controls of your desktop work.
- **Keys**: you can use the whole app from the keyboard. These are the first keys to know, and Settings → Keys lists the rest:

| Key | Action |
|---|---|
| Arrows, or `h` `j` `k` `l` | Move the selection |
| Enter | Open or play |
| `m` | Open the menu of the selection |
| `/` or Ctrl+F | Search |
| Space | Play or pause |
| Ctrl+Left, Ctrl+Right | Skip back 10 seconds, skip forward 30 seconds (you can change both) |
| `n` | The next episode |
| `v` | Turn the subtitles on or off |
| `9`, `0`, Shift+M | Quieter, louder, mute |
| `p` | Open or close Now Playing |
| Shift+F | Fullscreen for the player window |
| Ctrl+R | Sync with the server |
| Esc | Back |
| Ctrl+, | Settings |

The player window has some keys of its own: `p` also pauses, `m` mutes, `f` is fullscreen, and Left and Right skip.

### How it works

JellyShelf for Linux is two programs. The daemon does the work, and the desktop app shows it.

- **Daemon** (`jellyshelf-cli`): the Swift core of JellyShelf, the same code as the Apple apps. It syncs with Jellyfin, plays the video, downloads, and keeps the library.
- **Swift on Linux**: the daemon contains the Swift standard library, so you do not install Swift.
- **Library**: a SQLite database in `~/.local/share/jellyshelf`.
- **Video**: libmpv, the player library of mpv, in a window that the daemon opens. It decodes on the GPU where mpv knows that this is safe. JellyShelf does not read your mpv configuration, but you can add mpv options in Settings → Playback.
- **Downloads**: libcurl.
- **Sign-in**: the daemon keeps the tokens in the keyring of your desktop (GNOME Keyring or KWallet) through libsecret. If no keyring runs, it keeps them in a file that only your user can read.
- **Control API**: the app talks to the daemon over HTTP on 127.0.0.1 only, with a token from a file that only your user can read. The daemon sends each change to the app at once (server-sent events).
- **Media keys**: the daemon shows what plays to the desktop over D-Bus (MPRIS).
- **Desktop app** (`jellyshelf-gui`): Rust and GPUI, the UI framework of the Zed editor. GPUI draws the full window on the GPU with Vulkan, or with OpenGL ES if Vulkan is not available. The app connects directly to Wayland or X11, with no GTK or Qt.
- **One daemon**: if a daemon runs, the app attaches to it. If no daemon runs, the app starts one, and stops it when the app closes.

### Requirements

- A Jellyfin server. JellyShelf is tested with Jellyfin 12.4, and not with older versions.
- x86_64 or aarch64, with glibc 2.39 or later: Ubuntu 24.04 or later, Debian 13 or later, Fedora 40 or later, and rolling distros.
- The daemon: mpv (libmpv), libsecret, SQLite, libcurl and D-Bus.
- The desktop app: Vulkan or OpenGL ES with a driver for your GPU, on Wayland or X11. A desktop install has most of these already. `jellyshelf-gui --check` lists what the app needs and what is missing.
- Save as File: xdg-desktop-portal, for the window where you choose the folder. Most desktops have it.
- The installer: curl, tar, sha256sum and openssl.

### Install

You do not need root:

```bash
curl -fsSL https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/releases/latest/download/install.sh | bash
```

The installer puts JellyShelf in `~/.local/opt/jellyshelf` and links `jellyshelf-gui` and `jellyshelf-cli` into `~/.local/bin`. If that directory is not on your `$PATH`, the installer tells you the line to add. It also adds JellyShelf to the app menu of your desktop.

The installer checks the signature and the checksum of the release, and it does not install a release that fails.

It also checks the system libraries of the daemon and of the desktop app. If one is missing, the installer prints the command that installs it on Arch, Debian, Ubuntu and Fedora. On other distros, it tells you what is missing.

### Start

Open JellyShelf from the app menu, or run:

```bash
jellyshelf-gui
```

On the first start, click **Add Server**, type the address of your server, and sign in. The first sync can take some time if your library is large. The bottom of the sidebar shows its progress.

### Stop

Close the window of the app. If the app started the daemon, the daemon stops too, and the player window closes. JellyShelf keeps your position.

To watch with the app closed, start the daemon yourself, in its own terminal or in a tmux pane:

```bash
jellyshelf-cli serve
```

Then the app attaches to that daemon and does not start one. When you close the app, playback continues. To stop the daemon, press `Ctrl-C` in its terminal.

### Update

JellyShelf looks for a new release when it starts, and then every hour. It installs nothing until you click.

When a release is available, the bottom of the sidebar shows **Update to** and the version. Click it. Settings → Updates shows your version and has **Check Now**. The new version starts when you quit JellyShelf and open it again, so an update does not stop what you watch.

From the command line, with the app closed:

```bash
jellyshelf-cli update           # install the latest release
jellyshelf-cli update --check   # only tell whether a release is available
```

The install command does the same. Each update downloads the release, checks its signature and its checksum, and installs it. An app or a daemon that runs keeps the old version until it starts again.

### Uninstall

First close the app, and stop each `jellyshelf-cli serve`. Then run:

```bash
curl -fsSL https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/releases/latest/download/install.sh | bash -s -- --uninstall
```

This removes the programs, the links and the entries of the app menu. Your data stays. To remove all of it, delete these too:

- `~/.local/share/jellyshelf`: the library and the downloads.
- `~/.config/jellyshelf`: the settings and your themes.
- `~/.local/state/jellyshelf`: the log of the daemon, and the layout of the windows.
- `~/.cache/jellyshelf`: the artwork and the previews.
- The sign-in tokens: the keyring entries with the label JellyShelf. With no keyring, the tokens are in `secrets.json` in the data directory.

### Release files

Each release has one tarball for each architecture (`jellyshelf-<version>-linux-x86_64.tar.gz` and `jellyshelf-<version>-linux-aarch64.tar.gz`), `install.sh`, `SHA256SUMS` and `SHA256SUMS.sig`. The signature is Ed25519.

`jellyshelf-cli help` lists the other commands of the daemon, for example sign-in, sync, play and download.

### Support JellyShelf

JellyShelf for Linux is free. If it is useful to you, you can support its work with a tip on [PayPal](https://paypal.me/tuaregoxffff) or [Ko-fi](https://ko-fi.com/tuaregoxffff). It is optional, and nothing in the app depends on it.

For help with a problem, see [Support](SUPPORT.md).

---

## Apple

JellyShelf for iPhone and iPad is on the [App Store](https://apps.apple.com/app/id6849975274). It is free. The Mac and Apple TV apps are waiting for Apple's review, and they will be on the same page.

One optional purchase, **JellyShelf Pro** (US $4.99), adds these on iPhone, iPad and Mac:

- Downloads and Keep Downloaded
- Save as File
- Watch Together
- Find Subtitles

Everything else is free, and nothing on Apple TV needs Pro. You buy it once, and it works on all the devices with your Apple Account. JellyShelf has no videos of its own, with or without Pro: you need a Jellyfin server.

This chapter describes version 1.0.4 and later.

### Requirements for Apple devices

- **iPhone and iPad**: iOS 18 or iPadOS 18, or later.
- **Mac**: macOS 15 or later. It is a real Mac app, not the iPad app on a Mac.
- **Apple TV**: tvOS 18 or later.
- **A Jellyfin server**: JellyShelf is tested with Jellyfin 12.4, and not with older versions.

### iPhone, iPad and Mac

<table>
<tr><td align="center" width="50%"><img src="screenshots/ipad/home.webp" width="440" alt="Home"><br><b>Home</b></td><td align="center" width="50%"><img src="screenshots/ipad/movies.webp" width="440" alt="Movies"><br><b>Movies</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/ipad/movie.webp" width="440" alt="A movie"><br><b>A movie</b></td><td align="center" width="50%"><img src="screenshots/ipad/series.webp" width="440" alt="A show and its episodes"><br><b>A show and its episodes</b></td></tr>
<tr><td align="center" width="50%"><img src="screenshots/ipad/player.webp" width="440" alt="Player"><br><b>Player</b></td><td align="center" width="50%"><img src="screenshots/ipad/search.webp" width="440" alt="Search"><br><b>Search</b></td></tr>
</table>

These are from the iPad simulator, with versions 1.0.2 and 1.0.4 and the films of Jellyfin's public demo server.

The library works as it does on Linux: the same sidebar, tabs, pages, search and sort, the same playlists and collections, and the same live updates.

- **First start**: Add Server opens by itself. Type the address of your server, then sign in with a user name and a password, or with Quick Connect. You can add more than one server.
- **Menus**: touch and hold an item, or right-click it on a Mac, for Mark as Played, Add to Favorites, Download, Add to Playlist and the other commands.
- **Player**: chapters, speed, audio and subtitles, streaming quality, the sleep timer, picture in picture and AirPlay. You can read the story, the cast and the ratings while you watch. Each show and movie remembers its audio and its subtitles.
- **Skip buttons, Autoplay and seek bar previews**: as on Linux.
- **Find Subtitles and Watch Together**: as on Linux, with JellyShelf Pro.
- **Original quality when possible**: the app plays the original file if Apple's video framework can. If it cannot, or if the bitrate is above your quality limit, your server converts the video.
- **Downloads**: a movie, an episode, a season, a full show or a home video. They go on in the background. If your device cannot play the original file, your server makes an MP4 file, and JellyShelf downloads that one. Separate subtitle files do not come with a download. Keep Downloaded works as on Linux.
- **Offline**: the library, the search and your downloads work with no server. Your progress, played marks and favorites go to the server when it is back.
- **Save as File**: save the original file, or an MP4 file for Apple devices, in a folder that you choose. As with downloads, your server decides if your account can do this.
- **Metadata**: the administrator of a server with Jellyfin 12.2 or later can edit the metadata, fix a wrong match and choose a better picture.
- **Settings**: choose **Servers** at the top of the sidebar. The settings are in that list, below your servers.
- **Version**: the bottom of the sidebar shows the version of JellyShelf and of your server.

### Apple TV

- **First start**: Add Server looks for the Jellyfin servers on your local network. Select one, or type its address. Then the app shows a Quick Connect code. To use a password, select **Sign In with Password**.
- **All your servers at once**: the sidebar has Search, then the Home, the libraries and the playlists of each server, then Settings. Search looks in all of them.
- **Menus**: press and hold an item.
- **Player**: Apple's own video player, with its audio and subtitle menus, chapters, speed, Favorite and the sleep timer.
- **Skip Intro and Autoplay**: Skip Intro shows on the video. At the end of an episode, the next one starts after a countdown.
- **Top Shelf**: move JellyShelf to the top row of the Home Screen. The Top Shelf then shows Continue Watching and Next Up from the server that you used last.
- **Remote control**: turn it on in Settings → Remote Control.
- **Not on Apple TV**: downloads, Save as File, Watch Together, Find Subtitles, the metadata commands, picture in picture and seek bar previews. You choose the audio and the subtitles in the player, not on the page of a movie.
- **Storage**: tvOS can delete the library of an app when it needs space. JellyShelf then gets it from your server again. Your servers and your settings stay.

### How the Apple apps work

- **No daemon**: the Swift core of JellyShelf is inside the app. It is the same code as the daemon on Linux.
- **Video**: AVPlayer, Apple's video framework. The Apple apps do not use mpv.
- **Library**: a SQLite database in the storage of the app.
- **Sign-in**: the tokens are in the Keychain.
- **Updates**: from the App Store.

---

## License

The source code of JellyShelf is not public. The MIT license in [LICENSE](LICENSE) covers the release files of JellyShelf for Linux.
