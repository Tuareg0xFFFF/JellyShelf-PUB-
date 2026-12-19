# JellyShelf Support

JellyShelf is a Jellyfin client for the Linux desktop. Here is how to get help, report a problem, or ask for a feature.

Last updated: December 19, 2026

## How to get help

For a problem, open an issue on GitHub:

**https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/issues**

For a question or an idea, start a discussion:

**https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/discussions**

## Before you open an issue

Many problems come from the connection or from the server. Please check these first:

1. Your computer can reach your Jellyfin server. Open the address of the server in a browser.
2. The address, the user name and the password are correct.
3. You have the latest JellyShelf. `jellyshelf-cli update --check` tells you.
4. Your system has all of the parts that the app needs. `jellyshelf-gui --check` lists the parts that your system does not have, and the command that installs them.

## Report a bug

Please include:

- **The version of JellyShelf**: the bottom of the sidebar shows it. `jellyshelf-gui --version` prints it too.
- **Your system**: the distribution, the CPU (x86_64 or aarch64), the GPU, and Wayland or X11.
- **The version of your Jellyfin server.** JellyShelf is tested with Jellyfin 12.4.
- **The steps** that show the problem, the result that you expected, and the result that you got.
- **Pictures or a recording of the screen**, if they help.
- **If the app does not open**: the output of `jellyshelf-gui --check`.
- **For playback, download or sync problems**: the applicable lines from `~/.local/state/jellyshelf/daemon.log`. The logs of the three starts before are `daemon.log.1` to `daemon.log.3`. If you run `jellyshelf-cli serve` yourself, the log is in its terminal.

Do **not** post the address of your server, your user name, your password, a Quick Connect code or a sign-in token in a public issue. The log can contain the address of your server, the titles that you play and the paths of your home directory. Replace them before you post it.

## Questions and answers

**Does JellyShelf work without a Jellyfin server?**
No. JellyShelf is a client for Jellyfin, and it needs a server. Learn more at https://jellyfin.org.

**What does it cost?**
JellyShelf for Linux is free.

**Is there an app for iPhone, iPad, Mac or Apple TV?**
Not yet. These apps are in development, and they are not released.

**Which Linux systems does it run on?**
x86_64 or aarch64 with glibc 2.39 or later: Ubuntu 24.04 or later, Debian 13 or later, Fedora 40 or later, and rolling distros. The [README](README.md#requirements) lists the libraries.

**I do not see Watch Together or Find Subtitles. Why?**
Your Jellyfin account needs the permission for each of them. The administrator of the server gives it. For Find Subtitles, the server also needs a subtitle provider.

**I do not see Skip Intro or the previews on the seek bar. Why?**
Your server must have the data. Skip buttons need the media segments of the video, and previews need trickplay images. The administrator of the server turns them on.

**Why does the video open in a second window?**
The daemon plays the video with mpv, in a window of its own. The app is the remote control of that window.

**Can I use more than one server?**
Yes. Each server keeps its own library and its own downloads.

**Can I watch with the app closed?**
Yes. Run `jellyshelf-cli serve` in its own terminal or in a tmux pane. The app attaches to it, and playback continues when you close the app.

**Does JellyShelf send my data to other places?**
It talks only to your Jellyfin servers, and to GitHub for updates. See [PRIVACY.md](PRIVACY.md).

**How do I delete my data?**
See [PRIVACY.md](PRIVACY.md#delete-your-data).

## Ask for a feature

Open an issue with a title that starts with "Feature request:". Describe what you want to do.

## Privacy

See [PRIVACY.md](PRIVACY.md) for the privacy policy.
