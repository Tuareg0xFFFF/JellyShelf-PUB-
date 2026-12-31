# JellyShelf

![JellyShelf for Linux: the desktop app on Home (left) and the player window (right)](screenshots/linux/apps.png)

JellyShelf is an independent, third-party client for [Jellyfin](https://jellyfin.org), the self-hosted media server. It is not affiliated with the Jellyfin project. It plays the movies, the shows and the home videos of your server on iPhone, iPad, Mac, Apple TV and the Linux desktop.

- **Linux**: free.
- **Apple**: one app for iPhone, iPad, Mac and Apple TV, from the App Store. It is free, with one in-app purchase, JellyShelf Pro. See [Apple](#apple).
  [JellyShelf in the App Store](https://apps.apple.com/app/id6849975274): for iPhone and iPad now, and for Mac and Apple TV after the review of Apple.

JellyShelf is in active development. Each Linux release is signed, and the installer and the updater check the signature before they install it. Automatic tests cover the core, the desktop app and the Apple apps.

What you get:

- Native apps: a SwiftUI app on iPhone, iPad, Mac and Apple TV, and a desktop app on Linux. They are not web pages in a window.
- Your library on your device. You can browse and search it when the server is off.
- Downloads for offline play, on iPhone, iPad, Mac and Linux. Keep Downloaded gets the next episodes of a show, and removes the watched ones.
- Skip Intro, and a countdown to the next episode.
- Playlists, collections and folders that play as one list.
- Watch Together: watch one video with other people, each on their own device. It is on iPhone, iPad, Mac and Linux.
- Remote control: other Jellyfin apps can cast to JellyShelf, after you turn it on.
- Save as File: a video as a normal file, in a folder that you choose. It is on iPhone, iPad, Mac and Linux.
- For the administrator of a server: change the metadata, correct a wrong match and choose a different picture. It is on iPhone, iPad, Mac and Linux.
- On Linux: the video in its own window, with the decoder of mpv and the controls of JellyShelf, previews on the seek bar, and 40 themes, light and dark.
- On iPhone, iPad and Mac: picture in picture and AirPlay. Version 1.0.4 and later have the player of JellyShelf, with chapters, preview pictures and playback speed.
- On Apple TV: the video player of Apple, and the Top Shelf.

> For help, see [Support](SUPPORT.md). For a question or an idea, start a [discussion](https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/discussions). For your data, see [Privacy](PRIVACY.md).
>
> ❤️ JellyShelf for Linux is free. If it is useful to you, you can support its work with a tip on [PayPal](https://paypal.me/tuaregoxffff) or [Ko-fi](https://ko-fi.com/tuaregoxffff).

The pictures show a real library. The titles and the artwork belong to their owners. The picture of Skip Intro shows an invented show.

---

## Linux

One install gives you two programs:

- **JellyShelf** (`jellyshelf-gui`): the desktop app. It draws with the GPU.
- **The daemon** (`jellyshelf-cli`): it keeps the library, plays the video and downloads. The app starts it for you.

There is no terminal app.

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

### The library

- **Sidebar**: Home, a row for each library of your server, and Playlists. The server menu at the top changes to another server.
- **Home**: Continue Watching, Next Up, the latest items of each library, and Favorites.
- **Tabs**: a movie library has Movies, Collections and Genres. A show library has Shows, Next Up and Genres. A library of home videos has Folders, All and Genres.
- **Detail pane**: the picture, the progress, the download state and the description of the selected item. A click selects an item, and a second click opens or plays it.
- **Pages**: a movie has its cast and crew, its chapters, its audio and subtitle tracks, its versions and More like this. A show has its seasons and episodes. You can select and copy a description. A person has all of their titles.
- **Sort**: by name, date added, release date, rating, runtime, date played or play count, in both directions. The app remembers the order of each list.
- **Search**: people, genres, collections, movies, shows, episodes and videos, in one field.
- **Playlists and collections**: make them, change them and delete them in the app. The server decides if your account can change collections.
- **Menus**: right-click an item for Mark as Played, Add to Favorites, Download, Add to Playlist and the other commands.
- **Metadata**: the administrator of a server with Jellyfin 12.2 or later can change the metadata (Edit Metadata…), correct a wrong match (Identify…) and choose a different picture (Choose Picture…).
- **Back and Forward**: the buttons in the header, or Alt+Left and Alt+Right. The back and forward buttons of a mouse also work, and so does a sideways swipe on a touchpad.

### Playback

- **Player window**: the video plays in a window of its own. It has the seek bar, the chapters, the tracks, the playback speed, the volume and fullscreen. The desktop app is the remote control of this window, with the same controls, the queue, and the story, the cast and the ratings of what plays.
- **Direct play or transcode**: mpv plays the original file. When your quality limit is lower than the bitrate of the file, the server converts the video.
- **Streaming quality**: one limit for the home network and one for the internet, from 80 Mbps to 420 kbps, or Maximum. The default is Maximum.
- **Audio and subtitles**: JellyShelf remembers your choice for each show and each movie. You can also set the preferred languages. One press turns the subtitles on or off, and JellyShelf remembers that for each spoken language.
- **Ends at**: the time at which the video ends, beside the time that is left.
- **Retry**: if a video cannot play, the app says why. Retry then goes on at the same place.
- **Subtitles from the internet**: Find Subtitles searches through your Jellyfin server and adds the subtitle to the item. The server needs a subtitle provider, and your account needs the permission.
- **Skip buttons**: Skip Intro, Skip Credits, and buttons for recaps, previews and commercials. For each type, choose Off, Ask or Skip automatically. The server must have the media segments of the video.
- **Autoplay**: when a video ends, the next one starts after a countdown of 10 seconds. For an episode with marked credits, the countdown starts over the credits, and Watch Credits stops it. A playlist, a collection or a folder plays to its end, in order or shuffled.
- **Previews on the seek bar**: the picture at the time under the pointer. The server must have trickplay images.
- **Sleep timer**: 5, 15, 30 or 60 minutes, or the end of the item.
- **Media keys**: the media keys and the media controls of your desktop work (MPRIS).

### Downloads and offline use

- **Download**: a movie, a video, an episode, a season or a full show. JellyShelf downloads the original file, with its text subtitles. The badge on a picture starts a download, and stops it.
- **Save as File**: save the original of a video as a normal file in a folder that you choose. The server decides if your account can download.
- **Keep Downloaded**: for a show, JellyShelf keeps the next 1, 3, 5 or 10 episodes on your computer. It removes such an episode after you watch it.
- **Offline**: the library, the search and the downloads work with no server. Your progress, played marks and favorites go to the server when it is back.
- **Storage**: Settings → Storage shows the space that the downloads use, for each server.

### With your server

- **Sign-in**: a user name and a password, or Quick Connect. JellyShelf can find the Jellyfin servers on your local network. You can add more than one server.
- **Live updates**: a change on the server shows in the app at once.
- **Remote control**: other Jellyfin apps can cast to JellyShelf and control it. This is off by default. Turn it on for each server in Settings → Servers.
- **Watch Together**: make a group or join one, and the video plays at the same time for each member. It uses SyncPlay of Jellyfin, so the members can use other Jellyfin apps.

### Themes and keys

- **Themes**: 40 built-in themes, for example JellyShelf, Tokyo Night, Catppuccin, Gruvbox, Nord and Rosé Pine. Choose a light one and a dark one, an accent color, the font and the text size. Put your own theme files (JSON) in `~/.config/jellyshelf/themes/`.
- **Omarchy**: on [Omarchy](https://omarchy.org), choose Follow Omarchy. JellyShelf then changes its theme with your desktop.
- **Keys**: you can browse, search and control the player from the keyboard. Settings → Keys lists all of the keys. These are the first ones to know:

| Key | Action |
|---|---|
| Arrows, or `h` `j` `k` `l` | Move the selection |
| Enter | Open or play |
| `m` | The menu of the selection |
| `/` or Ctrl+F | Search |
| Space | Play or pause |
| Ctrl+Left, Ctrl+Right | Skip back 10 seconds, skip forward 30 seconds |
| `n` | The next episode |
| `v` | Turn the subtitles on or off |
| `9`, `0`, Shift+M | Quieter, louder, mute |
| `p` | Open or close Now Playing |
| Shift+F | Fullscreen of the player window |
| Ctrl+R | Sync with the server |
| Esc | Back |
| Ctrl+, | Settings |

### How it works

The daemon does the work, and the desktop app shows it.

- **Daemon** (`jellyshelf-cli`): the Swift core of JellyShelf, the same code that the Apple apps use. It syncs with Jellyfin, keeps the library, plays the video and downloads.
- **Swift on Linux**: the daemon contains the Swift standard library, so you do not install Swift.
- **Library**: a SQLite database in `~/.local/share/jellyshelf`.
- **Video**: libmpv, the player library of mpv, in a window that the daemon opens. mpv decodes on the GPU where that is safe. JellyShelf does not read your own mpv configuration.
- **Downloads**: libcurl.
- **Sign-in**: the daemon keeps the tokens in the keyring of your desktop (GNOME Keyring or KWallet) through libsecret. If no keyring runs, it keeps them in a file that only your user can read.
- **Control API**: the app talks to the daemon over HTTP on 127.0.0.1 only. It uses a token from a file that only your user can read. The daemon sends each change to the app at once (server-sent events).
- **Media keys**: the daemon shows the item that plays to the desktop over D-Bus (MPRIS).
- **Desktop app** (`jellyshelf-gui`): Rust and GPUI, the UI framework of the Zed editor. GPUI draws the full window on the GPU with Vulkan, or with OpenGL ES if Vulkan is not available. The app connects directly to Wayland or X11, with no GTK or Qt.
- **One daemon**: if a daemon runs, the app attaches to it. If no daemon runs, the app starts one, and stops it when the app closes.

### Requirements

- A Jellyfin server. JellyShelf is tested with Jellyfin 12.4. It is not tested with older versions.
- x86_64 or aarch64, with glibc 2.39 or later: Ubuntu 24.04 or later, Debian 13 or later, Fedora 40 or later, and rolling distros.
- The daemon: mpv (libmpv), libsecret, SQLite, libcurl and D-Bus. On Fedora, `mpv-libs` is in RPM Fusion.
- The desktop app: Vulkan or OpenGL ES with a driver for your GPU, on Wayland or X11. A desktop install has most of these already. `jellyshelf-gui --check` lists the parts that your system does not have, and the command that installs them.
- The installer: curl, tar, sha256sum and openssl.

### Install

You do not need root:

```bash
curl -fsSL https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/releases/latest/download/install.sh | bash
```

The installer puts JellyShelf in `~/.local/opt/jellyshelf` and links `jellyshelf-gui` and `jellyshelf-cli` into `~/.local/bin`. If that directory is not on your `$PATH`, the installer tells you the line to add. It also adds JellyShelf to the app menu of your desktop.

The installer checks the signature and the checksum of the release. It does not install an unsigned release, and it stops if `openssl` is not on your system.

Then it checks the system libraries of the daemon and of the desktop app. If your system does not have a library, the installer prints the command that installs it on your distro.

### Start

Open JellyShelf from the app menu, or run:

```bash
jellyshelf-gui
```

On the first start, the app shows No Servers. Click **Add Server**, type the address of your server, and sign in. The first sync can take some time if your library is large. The bottom of the sidebar shows its progress.

### Stop

Close the window of the app. If the app started the daemon, the daemon stops too: the player window closes, and your position goes to the server.

To watch with the app closed, start the daemon yourself, in its own terminal or in a tmux pane:

```bash
jellyshelf-cli serve
```

Then the app attaches to that daemon and does not start one. When you close the app, playback continues. To stop the daemon, press `Ctrl-C` in its terminal.

### Update

JellyShelf looks for a new release when it starts, after each new connection to its daemon, and each hour. It installs a release only after you click.

When a release is available, the bottom of the sidebar shows **Update to** and the version. Click it. Settings → Updates has the same button, shows the status, and has **Check Now**. After the install, the app says: *Version … is installed. Quit JellyShelf and open it again to use it.* What plays goes on until you quit.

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

Each release has one tarball for each architecture (`jellyshelf-<version>-linux-x86_64.tar.gz` and `jellyshelf-<version>-linux-aarch64.tar.gz`), `install.sh`, `SHA256SUMS` and `SHA256SUMS.sig`. The signature is Ed25519. The installer and the updater check the signature and the checksum.

The daemon is also a command line. `jellyshelf-cli help` lists its commands, for example sign-in, sync, play and download.

### Support JellyShelf

JellyShelf for Linux is free. If it is useful to you, you can support its work with a tip on [PayPal](https://paypal.me/tuaregoxffff) or [Ko-fi](https://ko-fi.com/tuaregoxffff). It is optional, and nothing in the app depends on it.

For help with a problem, see [Support](SUPPORT.md).

---

## Apple

JellyShelf for iPhone, iPad, Mac and Apple TV comes from the App Store. It is free, with one in-app purchase, **JellyShelf Pro**. Pro unlocks these features on iPhone, iPad and Mac:

- Downloads and Keep Downloaded
- Save as File (version 1.0.4 or later)
- Watch Together
- Find Subtitles

All other features are free. You buy Pro one time, and it covers all of your devices. It does not add any videos.

[JellyShelf in the App Store](https://apps.apple.com/app/id6849975274): for iPhone and iPad now, and for Mac and Apple TV after the review of Apple.

### Devices and requirements

- **iPhone and iPad**: iOS 18 or iPadOS 18, or later.
- **Mac**: macOS 15 or later. It is a Mac app, not an iPad app on the Mac.
- **Apple TV**: tvOS 18 or later.
- **A Jellyfin server.** JellyShelf is tested with Jellyfin 12.4. It is not tested with older versions.

### iPhone, iPad and Mac

- **Sign-in**: Add Server opens on the first start. Type the address of your server. Then sign in with a user name and a password, or with Quick Connect. You can add more than one server.
- **The library**: the sidebar has Home, a row for each library of your server, and Playlists. Home has Continue Watching, Next Up, the latest items of each library, and Favorites. Each library has the same tabs as on Linux.
- **Pages, search and sort**: the same as on Linux. A movie has its cast, its chapters, its versions, its audio and subtitle tracks, and More Like This.
- **Playlists and collections**: make them, change them and delete them in the app. The server decides if your account can change collections.
- **Menus**: touch and hold an item, or right-click it on a Mac, for Mark as Played, Add to Favorites, Download, Add to Playlist and the other commands.
- **Player** (version 1.0.4 or later): the controls of JellyShelf, with chapters, playback speed, audio and subtitles, the quality of the stream, the sleep timer, picture in picture, AirPlay and Now Playing. While you watch, you can read the story, the cast and the ratings. An older version has the video player of Apple, with picture in picture, AirPlay, Now Playing and the sleep timer.
- **Direct play or transcode**: AVPlayer plays the original file when it can. If it cannot, or if your quality limit is lower than the bitrate of the file, the server converts the video.
- **The same as on Linux**: Skip Intro and the other skip buttons, Autoplay, Find Subtitles, Watch Together and the streaming quality.
- **Previews on the seek bar** (version 1.0.4 or later): the picture at the time that you choose. The server must have trickplay images.
- **Downloads**: a movie, a video, an episode, a season or a full show. JellyShelf downloads the original file when AVPlayer can play it. If AVPlayer cannot play it, the server converts the video, and JellyShelf downloads the MP4 file that the server makes. Keep Downloaded works as on Linux.
- **Save as File** (version 1.0.4 or later): save a video as a normal file in a folder that you choose. The server decides if your account can download.
- **Metadata** (version 1.0.4 or later): the administrator of a server with Jellyfin 12.2 or later can change the metadata, correct a wrong match and choose a different picture.
- **Offline**: the library, the search and the downloads work with no server. Your progress, played marks and favorites go to the server when it is back.
- **Settings**: the Servers list has Remote Control, Downloads, Playback and Streaming Quality. To open it from a library, choose **Servers** at the top of the sidebar.
- **Version**: the bottom of the sidebar shows the version of JellyShelf and of your server.

### Apple TV

- **Sign-in**: Add Server looks for the Jellyfin servers on your local network. Select one, or type its address. Then the app shows a Quick Connect code. To use a password, select **Sign In with Password**.
- **All of your servers at once**: the sidebar has Search, then the Home, the libraries and the playlists of each server, then Settings.
- **Search, sort, playlists and collections**: the same as on iPhone and iPad. Press and hold an item for its menu.
- **Pages**: a movie, a show, an episode and a person have their pages, with the cast and More Like This. The pages have no track pickers.
- **Player**: AVKit, the video player of Apple, with its own audio and subtitle menus, and with chapters, Favorite and the sleep timer. **Skip Intro** and **Next Episode** show on the video when they apply.
- **Top Shelf**: move JellyShelf to the top row of the Home Screen. The Top Shelf then shows Continue Watching and Next Up of the server that you used last.
- **Remote control**: Settings → Remote Control.
- **Not on Apple TV**: downloads, Watch Together, Find Subtitles, Save as File, the change of metadata, picture in picture, and previews on the seek bar.
- **Storage**: tvOS keeps the library of an app in a cache, and it can delete the cache when it needs space. JellyShelf then gets the library from your server again. Your servers and your settings stay.
- **Version**: the bottom of Settings shows it.

### How the Apple app works

- **One app**: the Swift core of JellyShelf is in the app. It is the same code as the daemon on Linux. Apple devices have no daemon.
- **Video**: AVPlayer of Apple. The controls are those of JellyShelf on iPhone, iPad and Mac (version 1.0.4 or later), and those of AVKit on Apple TV. The Apple app does not use mpv.
- **Library**: a SQLite database in the storage of the app. On Apple TV, it is in the cache.
- **Sign-in**: the tokens are in the Keychain.
- **Updates**: the App Store installs them.

---

## License

The source code of JellyShelf is not public. The MIT license in [LICENSE](LICENSE) covers the release files of JellyShelf for Linux.
