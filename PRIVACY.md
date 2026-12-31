# Privacy Policy for JellyShelf

Last updated: December 31, 2026

JellyShelf is a client for [Jellyfin](https://jellyfin.org), the self-hosted media server. It runs on iPhone, iPad, Mac and Apple TV (from the App Store), and on Linux (`jellyshelf-gui` and `jellyshelf-cli`). This policy covers all of them.

## The short version

- JellyShelf collects nothing for the developer. It has no analytics, no tracking, no ads, and no JellyShelf account.
- Your library, your progress and your downloads stay on your device and on the Jellyfin servers that you add.
- JellyShelf talks to your Jellyfin servers. On Linux, it also talks to GitHub for updates. On iPhone, iPad, Mac and Linux, an administrator who uses Identify or Choose Picture also gets preview pictures from their providers, for example The Movie Database. It talks to nothing else on the internet.

## What JellyShelf connects to

**Your Jellyfin servers.** All that JellyShelf shows and plays comes from the servers that you add: sign-in, library, artwork, video, subtitles and playlists. JellyShelf sends your progress, your played marks and your favorites to the server, as each Jellyfin client does. It identifies itself to the server with its name, its version, a device name and a random device id. The device name is the name of your computer on Linux and on a Mac, and the type of device ("iPhone", "iPad" or "Apple TV") on the other Apple devices. The person who runs the server decides what the server keeps.

**Subtitles from the internet.** When you use Find Subtitles, JellyShelf asks your Jellyfin server, and the server asks its subtitle provider. JellyShelf does not contact the provider. Find Subtitles is on iPhone, iPad, Mac and Linux.

**Pictures for Identify and Choose Picture (iPhone, iPad, Mac, and Linux from version 1.0.5).** Only an administrator of a Jellyfin server has these two commands. They show pictures that are not on your server yet, so JellyShelf loads the small previews directly from the providers that your server names. Usually this is image.tmdb.org, of The Movie Database. It can be a different host, for example that of a plugin on your server. The host sees your IP address, which picture you look at, and the name and the version numbers of JellyShelf and of the system. On Linux, it sees the name of the daemon (`jellyshelf-cli`) and the version of the curl library, and not the version of JellyShelf or the name of the system. From the picture, it can know the movie or the series. It does not get your account, your password, the address of your server or your library. JellyShelf loads these pictures only while one of the two windows is open, and it does not keep them. If you do not use the two commands, nothing goes to a provider.

**Watch Together and remote control.** Both go through your Jellyfin server. In a Watch Together group, the other members see what the group plays. Other apps can control JellyShelf only after you turn on remote control for that server. Watch Together is on iPhone, iPad, Mac and Linux. Remote control is on all of the devices.

**Your local network.** When JellyShelf searches for servers, it sends a short message to your local network, and the Jellyfin servers there answer it. Nothing in the message is about you. The Linux app and the Apple TV app search for servers. On iPhone, iPad and Mac, you type the address of the server, and JellyShelf does not search.

On iPhone, iPad and Mac, the system can ask for your permission before JellyShelf connects to your local network. JellyShelf uses this access only to connect to your Jellyfin servers.

**GitHub (Linux only).** The Linux app looks for a new release at github.com when it starts, after each new connection to its daemon, and each hour. It downloads a release only when you choose to update. The check contains nothing about you or your library. GitHub sees your IP address, as each website does.

**Nothing else.** JellyShelf contacts no other host, and never a server of the developer. On Linux, the app talks to its daemon over 127.0.0.1, with a key that changes on each start. Other computers cannot reach the daemon.

## Apple devices

The App Store does the updates and the in-app purchase of JellyShelf Pro. JellyShelf asks the App Store for the price, and whether your Apple Account has this purchase. JellyShelf does not get your name or your payment details. If you share analytics with app developers, Apple can send crash reports and totals about the use of the app to the developer. This is a setting of Apple, and you can turn it off:

- iPhone and iPad: Settings → Privacy & Security → Analytics & Improvements.
- Mac: System Settings → Privacy & Security → Analytics & Improvements.
- Apple TV: the Analytics & Improvements settings, in Settings → General.

## What JellyShelf keeps, and where

**On iPhone, iPad and Mac**, all of it stays in the storage of the app on your device: the library database, the artwork, the downloads, the skip times and your settings. The sign-in tokens are in the Keychain. JellyShelf does not keep your password. On iPhone and iPad, the downloads are not in the backups of the device.

With Save as File…, you put a video in a folder that you choose. That file is yours. It is outside JellyShelf, other apps can open it, and JellyShelf does not delete it. If the folder is in iCloud Drive or in a different service, that service gets the file. This is the same on Linux.

**On Apple TV**, tvOS keeps the files of an app in a cache, and it can delete the cache when it needs space:

- The cache: the library database, the artwork and the skip times. If tvOS deletes them, JellyShelf gets the library from your server again.
- The settings of the app: your list of servers (their names, their addresses and your user names), the remote-control setting, the device id and your other settings. They stay when tvOS deletes the cache.
- The Keychain: the sign-in tokens. JellyShelf does not keep your password.
- The Top Shelf: a file with the Continue Watching and Next Up items of the server that you used last, at most ten of each. The file has their titles, their progress and the addresses of their pictures on your server. Only JellyShelf and its Top Shelf extension can read it. The Top Shelf gets the pictures from your server.

**On Linux:**

- `~/.local/share/jellyshelf`: the library database, the downloads, the device id, and each video of Save as File… until it is complete.
- `~/.config/jellyshelf`: your settings and your themes.
- `~/.cache/jellyshelf`: the artwork, the previews of the seek bar, and the skip times.
- `~/.local/state/jellyshelf`: the layout of the windows, and the log of the daemon. The log can contain the address of your server and the titles that you play. It never leaves your computer.
- The sign-in tokens are in the keyring of your desktop (for example GNOME Keyring or KWallet), with the label JellyShelf. If no keyring runs, they are in `secrets.json` in the data directory, as plain text that only your user account can read. JellyShelf does not keep your password.

## Delete your data

**On all devices:**

- **Remove a server.** This deletes its sign-in token, its library on your device and its downloads. It changes nothing on the server. Files that you saved with Save as File… stay where you put them.
- **Sign out** of a server. This deletes the token only, and keeps the library and the downloads.

Where you find these commands:

- **iPhone, iPad and Mac**: in the Servers list, touch and hold the server (on a Mac, right-click it), then choose Delete Server or Sign Out. To open the Servers list from a library, choose Servers at the top of the sidebar. To delete all of the downloads, choose Remove All Downloads in the Downloads section of the list.
- **Apple TV**: Settings → the server → Delete Server or Sign Out.
- **Linux**: Settings → Servers.

**Remove JellyShelf from an Apple device.** Delete the app, and the device removes its data. Apple devices can keep Keychain items after you delete an app. To delete the sign-in tokens at once, remove your servers first.

**Remove JellyShelf from Linux.** The uninstaller removes the programs, but not your data:

```bash
curl -fsSL https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/releases/latest/download/install.sh | bash -s -- --uninstall
```

Then delete `~/.local/share/jellyshelf`, `~/.config/jellyshelf`, `~/.cache/jellyshelf` and `~/.local/state/jellyshelf`, and remove the JellyShelf entries from your keyring.

## Privacy of children

JellyShelf collects no data from anyone. This includes children under 13.

## Changes to this policy

A change is posted on this page, with a new date.

## Contact

For questions about this policy, open an issue at https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/issues.
