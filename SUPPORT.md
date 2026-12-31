# JellyShelf Support

JellyShelf is a Jellyfin client for iPhone, iPad, Mac, Apple TV and the Linux desktop. Here is how to get help, report a problem, or ask for a feature.

Last updated: December 31, 2026

## How to get help

For a problem, open an issue on GitHub:

**https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/issues**

For a question or an idea, start a discussion:

**https://github.com/Tuareg0xFFFF/JellyShelf-PUB-/discussions**

## Before you open an issue

Many problems come from the connection or from the server. Please check these first:

1. Your device can reach your Jellyfin server. On the same network, open the address of the server in a browser.
2. The address, the user name and the password are correct.
3. You have the latest JellyShelf. On Apple devices, the App Store has it. On Linux, `jellyshelf-cli update --check` tells you.
4. On Linux, your system has all of the parts that the app needs. `jellyshelf-gui --check` lists the parts that your system does not have, and the command that installs them.

## Report a bug

Please include:

- **The version of JellyShelf**:
  - iPhone, iPad and Mac: the bottom of the sidebar shows it. The bottom of the Servers list shows it too.
  - Apple TV: the bottom of Settings shows it.
  - Linux: the bottom of the sidebar shows it. `jellyshelf-gui --version` prints it too.
- **Your device and system**:
  - Apple devices: the model (for example iPhone 16, iPad Air, MacBook Air or Apple TV 4K) and the version of iOS, iPadOS, macOS or tvOS.
  - Linux: the distribution, the CPU (x86_64 or aarch64), the GPU, and Wayland or X11.
- **The version of your Jellyfin server.** JellyShelf is tested with Jellyfin 12.4. On Apple devices, the list of servers shows the version of each server: the Servers list on iPhone, iPad and Mac, and Settings on Apple TV.
- **The steps** that show the problem, the result that you expected, and the result that you got.
- **Pictures or a recording of the screen**, if they help.
- **For a playback problem on an Apple device**:
  - Tell if the video plays from a download or from the server.
  - Tell if the same video plays in the Jellyfin web app.
  - Give the format of the file: the container, and the codecs of the video, the audio and the subtitles. The Jellyfin web app shows them in the Media Info of the item.
- **If the app does not open on Linux**: the output of `jellyshelf-gui --check`.
- **For playback, download or sync problems on Linux**: the applicable lines from `~/.local/state/jellyshelf/daemon.log`. The logs of the three starts before are `daemon.log.1` to `daemon.log.3`. If you run `jellyshelf-cli serve` yourself, the log is in its terminal.

Do **not** post the address of your server, your user name, your password, a Quick Connect code or a sign-in token in a public issue. The log on Linux can contain the address of your server, the titles that you play and the paths of your home directory. Replace them before you post it.

## Questions and answers

**Does JellyShelf work without a Jellyfin server?**
No. JellyShelf is a client for Jellyfin, and it needs a server. Learn more at https://jellyfin.org.

**What does it cost?**
On Apple devices, JellyShelf is free. One in-app purchase, JellyShelf Pro (US $4.99), unlocks downloads, Keep Downloaded, Watch Together, Find Subtitles and, in version 1.0.4 or later, Save as File. You buy it one time, and it covers iPhone, iPad and Mac. Nothing on Apple TV needs it. JellyShelf for Linux is free, with all of its features.

**I bought JellyShelf Pro, and the app does not show it. What do I do?**
Open the Servers list (on Apple TV, Settings) and choose Restore Purchases. Use the same Apple Account that made the purchase.

**Which Apple devices does it run on?**
iPhone with iOS 18 or later, iPad with iPadOS 18 or later, Mac with macOS 15 or later, and Apple TV with tvOS 18 or later. The [README](README.md#apple) tells what each device has.

**Which Linux systems does it run on?**
x86_64 or aarch64 with glibc 2.39 or later: Ubuntu 24.04 or later, Debian 13 or later, Fedora 40 or later, and rolling distros. The [README](README.md#requirements) lists the libraries.

**Does the Apple TV app have all of the features?**
No. On Apple TV, JellyShelf has no downloads, no Save as File, no Watch Together, no Find Subtitles, no change of metadata and no picture in picture. tvOS keeps the files of an app only in a cache, so the Apple TV keeps no downloads.

**Why does the server convert some downloads on Apple devices?**
AVPlayer, the video player of Apple, cannot play some files, for example MKV files. For such a file, your server converts the video to an MP4 file, and JellyShelf downloads that file. The server must make the file first, so the download can take more time.

**I do not see Watch Together or Find Subtitles. Why?**
On Apple devices, both need JellyShelf Pro. Your Jellyfin account also needs the permission for each of them. The administrator of the server gives it. For Find Subtitles, the server also needs a subtitle provider. The Apple TV app has neither of them.

**I do not see Skip Intro or the previews on the seek bar. Why?**
Your server must have the data. Skip buttons need the media segments of the video, and previews need trickplay images. The administrator of the server turns them on. On iPhone, iPad and Mac, the previews need JellyShelf 1.0.4 or later. The Apple TV app shows no previews on the seek bar.

**Why does my iPhone, iPad or Mac ask for access to the local network?**
JellyShelf connects to your Jellyfin server, and the server is often on your local network. If you do not allow the access, JellyShelf cannot connect to a server on your local network. To change your answer, go to Settings → Privacy & Security → Local Network on iPhone and iPad, or to System Settings → Privacy & Security → Local Network on a Mac.

**How do I see JellyShelf on the Top Shelf of my Apple TV?**
Move JellyShelf to the top row of the Home Screen. The Top Shelf then shows Continue Watching and Next Up of the server that you used last.

**How do I let other Jellyfin apps control JellyShelf?**
Turn on remote control for the server. On iPhone, iPad and Mac, it is in the Remote Control section of the Servers list. On Apple TV, it is in Settings → Remote Control. On Linux, it is in Settings → Servers. Then cast to JellyShelf from the other app.

**Why does the video open in a second window on Linux?**
The daemon plays the video with mpv, in a window of its own. The app is the remote control of that window.

**Can I use more than one server?**
Yes. Each server keeps its own library and its own downloads. On Apple TV, all of your servers show in one sidebar.

**Can I watch with the app closed on Linux?**
Yes. Run `jellyshelf-cli serve` in its own terminal or in a tmux pane. The app attaches to it, and playback continues when you close the app.

**Can I watch while I use other apps on iPhone, iPad or Mac?**
Yes. Use picture in picture. The video then plays in a small window over your other apps.

**Does JellyShelf send my data to other places?**
No. It talks to your Jellyfin servers, and on Linux also to GitHub for updates. An administrator who uses Identify or Choose Picture also loads preview pictures from their providers. These two commands are on iPhone, iPad and Mac in version 1.0.4 or later, and on Linux in version 1.0.5 or later. See [PRIVACY.md](PRIVACY.md).

**How do I delete my data?**
Remove the server in JellyShelf. [PRIVACY.md](PRIVACY.md#delete-your-data) tells how on each device.

**Where do I find the address of my server?**
The person who set up your Jellyfin server knows it. If that person is not you, ask them.

## Ask for a feature

Open an issue with a title that starts with "Feature request:". Describe what you want to do.

## Privacy

See [PRIVACY.md](PRIVACY.md) for the privacy policy.
