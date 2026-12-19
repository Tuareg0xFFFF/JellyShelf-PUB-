# Privacy Policy for JellyShelf

Last updated: December 19, 2026

JellyShelf is a client for [Jellyfin](https://jellyfin.org), the self-hosted media server. This policy covers JellyShelf for Linux (`jellyshelf-gui` and `jellyshelf-cli`).

## The short version

- JellyShelf collects nothing for the developer. It has no analytics, no tracking, no ads, and no JellyShelf account.
- Your library, your progress and your downloads stay on your computer and on the Jellyfin servers that you add.
- JellyShelf talks to your Jellyfin servers, and to GitHub for updates. It talks to nothing else on the internet.

## What JellyShelf connects to

**Your Jellyfin servers.** All that JellyShelf shows and plays comes from the servers that you add: sign-in, library, artwork, video, subtitles and playlists. JellyShelf sends your progress, your played marks and your favorites to the server, as each Jellyfin client does. It identifies itself to the server with its name, its version, the name of your computer and a random device id. The person who runs the server decides what the server keeps.

**Subtitles from the internet.** When you use Find Subtitles, JellyShelf asks your Jellyfin server, and the server asks its subtitle provider. JellyShelf does not contact the provider.

**Watch Together and remote control.** Both go through your Jellyfin server. In a Watch Together group, the other members see what the group plays. Other apps can control JellyShelf only after you turn on remote control for that server.

**Your local network.** When you search for servers, JellyShelf sends one message to your local network, and the Jellyfin servers there answer it. Nothing in the message is about you.

**GitHub.** The app looks for a new release at github.com when it starts, after each new connection to its daemon, and each hour. It downloads a release only when you choose to update. The check contains nothing about you or your library. GitHub sees your IP address, as each website does.

**Nothing else.** JellyShelf never contacts a server of the developer. The app talks to its daemon over 127.0.0.1, with a key that changes on each start. Other computers cannot reach the daemon.

## What JellyShelf keeps, and where

- `~/.local/share/jellyshelf`: the library database, the downloads and the device id.
- `~/.config/jellyshelf`: your settings and your themes.
- `~/.cache/jellyshelf`: the artwork, the previews of the seek bar, and the skip times.
- `~/.local/state/jellyshelf`: the layout of the windows, and the log of the daemon. The log can contain the address of your server and the titles that you play. It never leaves your computer.
- The sign-in tokens are in the keyring of your desktop (for example GNOME Keyring or KWallet), with the label JellyShelf. If no keyring runs, they are in `secrets.json` in the data directory, as plain text that only your user account can read. JellyShelf does not keep your password.

## Delete your data

**Remove a server** in Settings → Servers. This deletes its sign-in token, its library on your computer and its downloads. It changes nothing on the server.

**Sign out** of a server. This deletes the token only, and keeps the library and the downloads.

**Remove JellyShelf.** The uninstaller removes the programs, but not your data:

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
