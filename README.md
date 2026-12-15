<p align="center">
  <img src="docs/logo.png" alt="Video Caster logo: a white play triangle sending waves out, on a purple tile" width="112">
</p>

# Video Caster

Play the videos on your Windows PC on your TV - a Chromecast, a TV with Chromecast built-in,
Google TV or an Apple TV. Drop videos on the window (or paste a video link), pick the TV, press
play.

**Windows download:** [Installer](https://github.com/TVAVAE/video-caster/releases/latest/download/VideoCaster-Setup.exe)
([all releases](https://github.com/TVAVAE/video-caster/releases)). The installer includes Python,
FFmpeg and FFprobe. A [portable executable](https://github.com/TVAVAE/video-caster/releases/latest/download/VideoCaster.exe)
is also available; it needs a separate FFmpeg installation.

Whatever the TV can't play by itself (H.265 10-bit, odd containers, DTS audio, picture
subtitles, ...) is converted on the fly while it plays, on the graphics chip when the PC has
one. You can still skip and rewind with the app or with the TV remote. Or put your whole PC
screen on the TV, with its sound.

<p align="center">
  <img src="docs/window.png" alt="Video Caster's window: a series episode playing on Living Room TV (shown in the header with a green dot), with the 'Skipping intro' countdown and the next episode suggested under the playlist" width="490">
</p>

## What's new in 0.4.0

- **Play a link**: paste a video link (Ctrl+V), drag one from the browser or choose *Add a
  link...* - a video on the web, a NAS or media server, an HLS stream or a live channel. It gets
  the same treatment as a file: converted when the TV can't play it, Dolby passthrough, skipping
  with the TV remote.
- **From Stremio**: choose *M3U Playlist* as Stremio's external player and open its playlist files
  with Video Caster (the installer adds it to *Open with* for `.m3u` / `.m3u8`). See
  [Play a link](#play-a-link).

0.3.10: **one window** - starting Video Caster while it's already open brings the open window
forward (videos you started it with are added there) instead of opening a second copy.
0.3.9: the check for a new version runs only when Video Caster opens - no timer; *Later* hides
the update bar until the next opening. 0.3.8: a check for a new version every time Video Caster opens (before, at most once a day).
0.3.7: **Video Caster starts again after an update** (after updating itself it could fail with
"Failed to load Python DLL" - start it from the Start menu once if that happened), **a Windows
notification for a new version** besides the bar in the window, and a daily check while it stays
open.

0.3.6: **the TV display is only on while it's cast** - Video Caster switches the extra screen
of *Second display* off after casting and whenever Windows switches it on by itself (untick
*Second display: off when it's not cast* to keep it on), and offers to switch the virtual display
back on if it's off in Device Manager. 0.3.5: the update check works (in 0.3.3 and 0.3.4 it
could fail with a certificate error: install 0.4.0 by hand once if you have one of those).

Earlier: 0.3.4 keeps the PC awake while something is on the TV, and the media keys control the
TV; 0.3.3 updates itself; 0.3.2 can install the virtual display in Setup; 0.3.1 brought the share panel, the live
bar, the TV in the header and the empty-playlist cards; 0.3.0 *Use the TV as a second display*;
0.2.1 low-delay screen mirroring; 0.2.0 *Cast your screen*. All versions and downloads:
[releases](https://github.com/TVAVAE/video-caster/releases).

## Features

**Playback**
- Plays files directly when the TV supports them; otherwise converts them with FFmpeg while
  they play - with Intel Quick Sync when available, else on the processor (x264).
- Converted videos are sent as HLS in 4-second pieces made on request, so skipping anywhere
  is quick, from the app or the TV remote.
- Adaptive quality (1080p, 720p, 480p): on weak Wi-Fi the TV lowers the picture quality instead
  of stalling.
- Keeps an eye on the TV: if its player gets stuck (sound but no picture) the app restarts it
  and carries on where you were. A slow connection is recognised as such.
- Remembers where you stopped in every video and marks videos as watched.
- Speed test of the connection to the TV.
- Keeps the PC awake while something is on the TV (and its screen on while it's shared), so a
  film or a shared screen doesn't stop when Windows would go to sleep.
- The keyboard's media keys control the TV while something is on it - and are left to other
  players the rest of the time.

**Audio**
- Choose the audio track by language and format, e.g. *English (DD+ Atmos, 5.1)*.
- Stereo downmix, 5.1 surround, or **Dolby passthrough**: Dolby Digital and Dolby Digital Plus
  (Atmos included) go to your soundbar or receiver untouched; DTS, TrueHD and AAC 5.1 are sent
  as Dolby Digital 5.1.
- Volume boost or normalize (evens out loud and quiet scenes), audio delay.

**Subtitles**
- Subtitles inside the video and `.srt` / `.vtt` files next to it (or in a `Subs` or
  `Subtitles` folder), listed by language.
- Remembers your subtitle language, so the next episodes start with the same.
- Drawn by the TV (size, colour, font and style change live), or burned into the picture -
  also for picture-based subtitles such as PGS.
- Delay and character set adjustable.
- **Search online**: find and download subtitles from OpenSubtitles, matched to your exact file -
  no account needed (see [Online subtitles](#online-subtitles)).

**Series**
- **Possible Next**: the next episode in the folder is suggested under the playlist and plays
  after the last video.
- **Up next**: when the end credits start (found from the picture), a 10-second countdown shows
  in the window and on the TV, then an *Up next* card while the next episode loads.
- **Skip intros**: a series' opening titles are found by comparing the sound of two episodes in
  the same folder; when they start, a 5-second countdown skips them.
- Pause with the TV remote during a countdown to cancel it. Both can be switched off.

**Links**
- **Play a link**: paste a video link (Ctrl+V), drag one from the browser, or choose *Add a
  link...*: a video on the web, a NAS or media server, or a stream from Stremio. It gets the same
  treatment as a file - converted when the TV can't play it, Dolby passthrough, your TV remote -
  and live streams play too (see [Play a link](#play-a-link)).

**Your screen**
- **Cast your screen**: the screen button shows your whole PC screen (mouse pointer included)
  on the TV, live, with the PC's sound. On a Chromecast or Google TV it uses Google's own screen
  mirroring and is a fraction of a second behind; on an Apple TV it's a few seconds behind.
  No extra software needed.
- **The TV as a second display**: an extra screen next to yours that shows on the TV - drag
  windows there and keep working on your own screen.

**Updates**
- Tells you when a new version is out (a bar in the window and a Windows notification), and
  installs it with one click (see
  [Windows installer](#windows-installer)). Can be switched off in the settings.

**One window**
- Starting Video Caster while it's already open brings the open window forward (videos you
  started it with are added there), so two copies can't save over each other's playlists,
  watch progress and settings.

**TVs**
- Chromecast, Google TV and TVs with Chromecast built-in - found automatically on your network.
- Apple TV / AirPlay: play, pause, seek and volume. Soft subtitles aren't available there (use
  *Burned In*). Less tested than Chromecast.

## Requirements

- Windows 10 or 11 (developed and tested on Windows 11)
- Python is needed only when running from source or building the executable
- The Windows installer includes FFmpeg and FFprobe. For a portable executable or source install,
  install [FFmpeg](https://ffmpeg.org) with `ffmpeg` and `ffprobe` on the PATH. The Gyan build from winget
  has everything, including Chromaprint for *Skip intros*:
  ```powershell
  winget install Gyan.FFmpeg
  ```
- The PC and the TV on the same network

## Install and run

### Windows installer

Download and run [**`VideoCaster-Setup.exe`**](https://github.com/TVAVAE/video-caster/releases/latest/download/VideoCaster-Setup.exe).
It installs Video Caster, FFmpeg (including
Chromaprint for intro detection), FFprobe, Start menu shortcuts and an uninstaller.
Python and a separate FFmpeg installation are not needed.

When installing for all users, leave **Allow TVs to connect on private local networks**
selected. This adds firewall rules for Video Caster on private networks, restricted
to devices on the local subnet; uninstall removes those rules. For a current-user
installation, allow Video Caster on private networks when Windows asks instead.
Make sure your trusted home network is set to **Private** in Windows.

Upgrading or uninstalling preserves playlists, settings and watch progress in
`%LOCALAPPDATA%\Video Caster\`. The installer is unsigned, so Windows may ask you
to confirm running it.

**Updates install themselves** (from 0.3.3 on): every time Video Caster opens, it checks in the
background for a new version - only then, not on a timer. When one is out, a bar in the window
says so, and (from 0.3.7 on) a Windows notification - once per version; clicking it brings the
window forward. *Update now* downloads the new Setup from GitHub, checks it against the
release's checksums, installs it over the old version - Windows asks for permission - and starts
Video Caster again. *Later* hides the bar until the next time you open Video Caster. The portable
executable gets a *Download* link to the release page instead.

### Windows executable

Double-click `VideoCaster.exe` from a Windows build. Python and the app's Python
libraries are included; FFmpeg and FFprobe must still be installed as described above.
Alternatively, put `ffmpeg.exe` and `ffprobe.exe` next to `VideoCaster.exe`, or in
`ffmpeg\bin` beside it (include any DLLs required by your FFmpeg build).

Allow **Video Caster** through Windows Firewall on **private networks** if prompted.
The PC and TV must be able to reach each other on the local network.

The executable keeps settings, playlists, watch progress, cache and logs in
`%LOCALAPPDATA%\Video Caster\`, so replacing or moving the executable preserves them.
Existing source installs keep using `app/state.json`; to transfer their settings,
close both versions and copy that file to `%LOCALAPPDATA%\Video Caster\state.json`.
The executable is unsigned; Windows may ask you to confirm running it.

### Run from source

Use Python 3 (tested with 3.12 for packaging and 3.15 for the original source app),
from [python.org](https://www.python.org/downloads/).

```powershell
git clone https://github.com/TVAVAE/video-caster.git
cd video-caster
python -m venv .venv
.venv\Scripts\activate
pip install -r app\requirements.txt
python app\main.py
```

You can also pass videos or folders: `python app\main.py "D:\Series\Some Show"`.
Other options: `--state <file>` (use another settings file), `--no-discovery` (don't look for
TVs), `--screenshot <file.png>` (save a picture of the window and exit).
The executable accepts the same options, e.g.
`.\VideoCaster.exe "D:\Series\Some Show"`.

The first time, Windows may ask whether Python may use the network: allow it on **private
networks** - the TV fetches the video from a small web server in the app.

## How to use

1. Click **Choose a TV** in the header and pick your TV. From then on the header shows the
   TV's name, with a green dot while it's connected (the TV shows a picture to confirm it).
   Click it for volume, mute, *Disconnect* and *Speed Test*, or to pick another TV.
2. **Drag videos or folders** onto the window, or right-click the playlist: *Add videos...*,
   *Add a folder...*, *Add a link...*. A copied video link goes in with **Ctrl+V**. Make more
   playlists with *New Playlist*. An empty playlist shows what you can put on the TV:

<p align="center">
  <img src="docs/home.png" alt="An empty playlist: What would you like on the TV? Play videos, Mirror my screen, Second display" width="490">
</p>

3. **Double-click** a video to play it. Use the buttons, the seek bar - or your TV remote.
4. The **gear button** opens the settings for the selected video:

<p align="center">
  <img src="docs/settings.png" alt="The settings panel: audio, subtitles, picture, conversion and episode options" width="540">
</p>

The bar at the bottom of the settings says whether the video is played as it is or converted,
and why. Every option has a **?** with an explanation. A few worth knowing:

| Setting | What it does |
| --- | --- |
| H.265 (HEVC) *Native Playback* | Sends H.265 video without converting it. Turn on if your TV plays H.265 itself. |
| *Quality* | Picture size when converting - lower it if playback stutters. |
| *Force Conversion* | Converts even when the TV could play the file (e.g. if it plays badly). |
| *Accelerate* | Use the graphics chip for converting; *Scrubbing* shows previews while dragging the seek bar. |
| *Up next at the credits* / *Skip intros* | Switch the series countdowns on or off. |

The settings are kept per PC: they apply to whichever TV you cast to.

### Play a link

A video doesn't have to be on this PC: **paste its link** (Ctrl+V) into the window, **drag** it
from the browser, or right-click the playlist and choose **Add a link...**. Links start with
`http://` or `https://` - a video file on the web, on a NAS or a media server, or an HLS stream
(`.m3u8`). The video goes from the link through this PC to the TV, so links only this PC can
reach work too.

- **From Stremio**: in Stremio's player settings, choose **M3U Playlist** as the external player.
  Stremio then gives you a small playlist file when you play something. The installer adds Video
  Caster to *Open with* for those files (`.m3u`, `.m3u8`): the first time, choose *Open with* >
  *Video Caster* and tick *Always*. The stream joins the playlist - with its name, if Stremio
  gives one - and the window comes forward. Stremio must stay open while it plays.
- **Playlist files** (`.m3u`, `.m3u8`) can also be dropped on the window or picked with
  *Add videos...*: the links and files in them are added.
- MP4 links the TV can play go to it as they are; anything else is converted while it plays,
  as for files - with the full-quality copy in the background once it's playing, so the TV
  remote can skip anywhere (for a link, that copy fetches the video a second time).
- **Live streams** (no end) play as a live stream: no skipping.
- For links, Video Caster doesn't read ahead: no preview pictures, no *Possible Next*, *Up next*
  or *Skip intros*. *Find subtitles online* searches by the video's name. Subtitles inside the
  video are listed with *(downloads the video first)*: choosing one reads the whole video first.
- Paid streaming services (Netflix, VTM GO, VRT MAX, Streamz, ...) protect their videos, so their
  links can't be played here: use their own cast button or app on the TV.

### Cast your screen

Click the **screen button** (the screen with an arrow, next to the gear). Its panel has two
choices: **Mirror my screen** - the TV shows what you see - or **Second display** (see
[below](#the-tv-as-a-second-display)). With more than one screen, pick which one to mirror.
Then *Start sharing*.

<p align="center">
  <img src="docs/share-panel.png" alt="The share panel: Show your screen on the TV, to Living Room TV; Mirror my screen or Second display; PC sound on the TV and Low delay switches; Cancel and Start sharing" width="392">
</p>

- **PC sound on the TV**: the sound is recorded as Windows plays it, so the PC must **not be
  muted** - the panel says so if it is. A low volume is fine: the TV still gets the sound at
  full strength.
- **Low delay** (on by default): on a Chromecast, Google TV or TV with Chromecast built-in, the
  app uses Google's own screen mirroring - the protocol Chrome's *Cast screen* uses. The TV
  shows the screen about 0.2 seconds after the PC, so the mouse pointer and videos from the
  browser follow along. Without it - on an Apple TV, with *Low delay* off, or on a TV that
  doesn't accept mirroring (the app then switches over by itself) - the screen goes as a video
  stream, about 6 seconds late: fine for a website, photos or a presentation.
- While your screen is on the TV, a red bar says so - what's shown where, how far behind, and
  the sound - with a sound button and **Stop sharing**:

<p align="center">
  <img src="docs/live-bar.png" alt="The live bar: LIVE, Your screen is on Living Room TV, About 0.2 s behind, PC sound on, a sound button and Stop sharing" width="490">
</p>

- *Stop sharing*, *Stop*, stopping with the TV remote, or playing a video ends it. Changing an
  option in the panel while sharing starts again with the new choice.
- No extra software is needed: the screen is captured with Windows' Desktop Duplication (via
  FFmpeg, encoded on the graphics chip when the PC has one) and the sound with Windows' own
  audio loopback. Your screen goes only to the TV you picked, and only while casting; mirroring
  is encrypted, as the protocol requires.

### The TV as a second display

Choose **Second display** in the screen button's panel to get an extra screen
to the right of yours that shows on the TV: move the mouse past the right edge of your screen,
drag windows there (or press Win+Shift+→), and keep working on your own screen. It's 1920 x 1080
and, on a Chromecast or Google TV, a fraction of a second behind.

- The extra screen is only on while it's cast: *Stop* (or playing a video) switches it off,
  and its windows come back to your own screen. Windows sometimes switches it on by itself
  (plugging in a monitor, docking, Win+P *Extend*); Video Caster then switches it off again
  while it runs. If you use the virtual display for something else too, untick *Second
  display: off when it's not cast* in the settings.
- If the driver is switched off in Device Manager, *Second display* offers to switch it back on
  (Windows asks once) - you don't need to keep it off yourself.
- Windows extends the desktop only onto displays it knows, so this needs a **virtual display**.
  Video Caster includes the free, open-source
  [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) (MIT
  license, signed by the SignPath Foundation). Install it right away by ticking *Install the
  virtual display* in Setup (when installing for all users), or later: the first time you choose
  *Second display*, Video Caster asks whether to install it, and Windows asks for admin
  permission - only once. Nothing is installed if you don't use the option.
- Uninstalling Video Caster (installed for all users) removes the driver too - but only if
  Video Caster installed it; a virtual display you set up yourself stays. To remove it by
  hand: Device Manager → *Display adapters* → *Virtual Display Driver* → *Uninstall device*
  (tick *Attempt to remove the driver*), then delete `C:\VirtualDisplayDriver`.

### Keyboard

| Key | Action |
| --- | --- |
| Space | Play / pause |
| Left / Right | Back 10 s / forward 30 s |
| Ctrl+Up / Ctrl+Down | TV volume |
| Enter | Play the selected video |
| Delete | Remove from the playlist |
| Ctrl+O | Add videos |
| Ctrl+V | Add copied video links (or video files copied in Explorer) |
| Media keys | While something is on the TV, also when Video Caster isn't the active window: play/pause, next video, previous = back 10 s, stop (also ends sharing the screen) |

Right-click a video in the playlist for more: play from the beginning, mark as (not) watched,
find subtitles online, show in Explorer (*Copy link* for a link).

## Online subtitles

Choose **Search online...** in the subtitle list, or right-click a video and choose
**Find subtitles online...**. No account or sign-up is needed.

1. The search starts straight away in your usual subtitle language; pick another language and
   press *Search* if you like. Subtitles made for exactly your file are marked with ✓ and listed
   first, then ones for the same release. If there are none in your language, the window says
   which languages do have some.
2. **Download & use** (or double-click) saves the file next to the video as
   `<video name>.<language>.online.srt` and switches to it straight away. Next time the app
   finds it by itself.

The subtitles come from OpenSubtitles through the free service the Stremio media player uses
(its *OpenSubtitles v3* add-on and its *Cinemeta* catalogue, to look up the IMDb id of a film or
series from the file name). That service is made for Stremio, so it could change at any time.

**Optional - your own OpenSubtitles API key.** Under **Account...** you can add an API key from
your own (free) OpenSubtitles account: sign up at [opensubtitles.com](https://www.opensubtitles.com),
open [API consumers](https://www.opensubtitles.com/consumers) in your profile and create one.
The search then also asks the official OpenSubtitles API: more results, with download counts.
User name and password are optional too - logged in, you get more downloads per day. They are
stored in the settings file, encrypted for your Windows account (Windows' own DPAPI). Empty the
key and press *Save* to stop using it.

## Privacy

Everything stays on your own network: the app talks only to your TVs (a cast screen goes only
to the TV you picked, and only while it's on). Only when you use the
online subtitle search, the video's file name, size and fingerprint (OpenSubtitles' file hash)
are sent to Stremio's subtitle service (`strem.io`) - and to OpenSubtitles.com if you added
your own API key. When you play a link, the app fetches that video from the link's own server
and passes it on to the TV; nothing else is sent there.

Every time it opens (and only then) the app asks GitHub
(`api.github.com`) for the newest Video Caster release - only that question, nothing about you
or your videos. Switch it off with *Updates* in the settings;
*About Video Caster* (also in the settings) checks right away.

## Third-party components

Two components are shipped with Video Caster but kept in their own projects; the build takes
them from their official releases instead of copying them into this repository:

| Component | Used for | Project | License | How the build gets it |
| --- | --- | --- | --- | --- |
| FFmpeg (Gyan full build) | Converting video, capturing the screen | [ffmpeg.org](https://ffmpeg.org), [gyan.dev builds](https://www.gyan.dev/ffmpeg/builds/) | GPLv3 | `-FFmpegDirectory` (an extracted build), installer only |
| Virtual Display Driver | *Second display* | [VirtualDrivers/Virtual-Display-Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) | MIT | Its release [25.7.23](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases/tag/25.7.23), pinned by SHA-256 - see [third_party/VirtualDisplayDriver](third_party/VirtualDisplayDriver/README.md) |

Their licenses are installed with Video Caster (`ffmpeg\` and `licenses\` in its folder).

## Files

| Path | What |
| --- | --- |
| `app/main.py` | The window (PySide6 / Qt) |
| `app/backend.py` | The engine: finding TVs, the media server, deciding how to play each file, FFmpeg, HLS, subtitles, credits and intro detection, OpenSubtitles, casting and mirroring the screen |
| `app/assets/` | The logo: `videocaster.ico` (exe, installer, shortcuts) and the window and taskbar icons |
| `tools/make_icon.py` | Draws the logo - change it there and run `python tools\make_icon.py` |
| `third_party/VirtualDisplayDriver/` | License and source of the virtual display driver for *Use the TV as a second display* (the build fetches the driver itself) |
| `app/state.json` | Your playlists, settings and watch progress (created on first run) |
| `app/cache/` | Converted pieces, thumbnails, extracted subtitles - leftovers are cleaned up automatically when the app starts |
| `app/videocaster.log` | What happened during playback - handy when something goes wrong |

The last three are personal or temporary and are kept out of git by `.gitignore`.
For the executable, those three paths are under `%LOCALAPPDATA%\Video Caster\`
instead of `app/`.

## Troubleshooting

- **The TV isn't listed** - the PC and the TV must be on the same network (not a work, guest or
  phone-hotspot Wi-Fi), and in Windows that network should be **Private**: on a *Public* network
  Windows blocks the TVs. Then use *Search again* in the TV menu.
- **The TV shows nothing or can't load the video** - allow Video Caster (or Python when running from source) through Windows Firewall on
  private networks. *Troubleshooting* (in the settings) shows the address the TV must reach.
- **Couldn't connect to a TV** - check that it is awake and on the same home network,
  then use *Search again*. Use the latest build; packaging must include the Python
  runtime's SSL support files for Chromecast and AirPlay connections to work.
- **Sound but no picture** - the app normally restarts the TV's player by itself; if not,
  *Disconnect* and connect again.
- **No sound with Passthrough** - your TV or soundbar doesn't take Dolby; choose *Stereo Downmix*.
- **No sound when casting the screen** - unmute the PC (a low volume is enough), and check that
  *PC sound on the TV* is on in the screen button's panel.
- **The screen on the TV is seconds behind** - check that *Low delay* is on in the screen
  button's panel (Chromecast and Google TV only). If the live bar says *About 6 s behind*, the
  TV didn't accept mirroring; the log says why.
- **Mirroring stutters or freezes** - switch *Low delay* off: the video stream is
  further behind but copes better with weak Wi-Fi.
- **Windows or the mouse vanish to the right** - an extra screen is still on: a virtual display
  switched on while Video Caster wasn't running (it switches it off when it starts), or one
  kept on with *Second display: off when it's not cast* unticked. Press Win+P and choose *PC
  screen only*, or Win+Shift+← to bring a window back.
- **Playback stutters** - run the *Speed Test*, or set *Quality* lower. On a weak connection the
  app switches to adaptive streaming by itself.
- **"Failed to load Python DLL" right after an update** - the update was installed, only
  starting again failed (updates to 0.3.6 and earlier). Start Video Caster from the Start menu;
  from 0.3.7 on it starts again by itself.
- **The window doesn't appear** - it opens where it was last closed; since 0.2.0 it moves back
  to your main screen when that spot is on a monitor that's no longer connected.
- **An old icon on the desktop after upgrading** - Windows keeps showing the icon it stored for
  the shortcut. Run `ie4uinit.exe -show` (or sign out and in again). Since 0.2.0 the shortcuts
  use their own icon file, so later upgrades show the right one.
- Details are in `app/videocaster.log`; *Troubleshooting* in the settings shows the setup and
  lets you copy it. For the executable, the log is `%LOCALAPPDATA%\Video Caster\videocaster.log`.

## For developers

### Build the Windows executable

Build on 64-bit Windows with 64-bit Python 3.12. From the project directory:

```powershell
.\build-windows.ps1
```

If PowerShell blocks local scripts, allow this script for the current invocation:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-windows.ps1
```

Use `-Python "C:\Path\To\python.exe"` to select a Python installation when creating
the build environment. The script creates `.venv-build`, installs
`requirements-build.txt`, and builds **`dist\VideoCaster.exe`** using PyInstaller.
It also fetches the Virtual Display Driver for *Use the TV as a second display* from that
project's release - one exact file, checked by hash and signature (see
`third_party/VirtualDisplayDriver/README.md`) - and puts it into the executable; pass
`-DisplayDriverZip <path>` to use a copy you downloaded yourself.
`VideoCaster.spec` includes dynamically loaded Chromecast and AirPlay modules;
only application code and dependency resources are bundled, never personal settings or cache.
FFmpeg is not bundled. Build output and the build environment are ignored by Git.
The build script isolates Windows DLL lookup from other tools on `PATH` to avoid
bundling incompatible copies of system libraries.

For a quick startup check without searching for TVs:

```powershell
.\dist\VideoCaster.exe --no-discovery --state "$env:TEMP\videocaster-smoke.json" --screenshot "$env:TEMP\videocaster-smoke.png"
```

The app should save a screenshot and exit. This checks startup; casting and playback
still need a real TV and FFmpeg. Distribute the executable as a GitHub Release asset
rather than committing the binary to the source repository.

To diagnose packaged startup failures, set `$env:VIDEOCASTER_BUILD_CONSOLE = "1"`
before building. This creates `dist\VideoCaster-debug.exe`, which prints errors to
a console. Remove that environment variable before making the normal windowed build:
`Remove-Item Env:\VIDEOCASTER_BUILD_CONSOLE`.

### Build the Windows installer

Install [Inno Setup](https://jrsoftware.org/isdl.php) (version 6.7 or later; for example
`winget install JRSoftware.InnoSetup`) and extract a
[Gyan FFmpeg full build](https://www.gyan.dev/ffmpeg/builds/) (the full build includes
Chromaprint and the screen capture *Cast your screen* needs). Point at the extracted folder
containing `bin` and `LICENSE`, and at Inno Setup's `ISCC.exe` (winget installs it in
`%LOCALAPPDATA%\Programs\Inno Setup 6` for the current user):

```powershell
.\build-installer.ps1 -FFmpegDirectory "C:\Tools\ffmpeg" -ISCC "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe"
```

This builds the app and **`dist\VideoCaster-Setup.exe`**. Use `-SkipAppBuild` to package
an already built `dist\VideoCaster.exe`, or `-DisplayDriverZip <path>` as above. The version
comes from `APP_VERSION` in `app/backend.py` - the one place to change it, since the app
compares it with the newest release to offer updates (`-Version` must match it). The exe, installer and shortcut icons
come from `app/assets/videocaster.ico`. `installer/VideoCaster.iss` defines installation, shortcuts, optional private
network firewall rules, and uninstall. FFmpeg's license and build information are
installed with it. Downloaded tools and staged payloads are not committed to Git.

### Check a packaged TV connection

This discovers a named TV and waits for a connection without starting playback:

```powershell
.\dist\VideoCaster.exe --check-device "Living Room" --report "$env:TEMP\videocaster-connection.json"
```

The JSON report includes success/failure, discovered devices and library import
errors. A companion `.log` file captures network-library messages. These reports
contain local TV names and addresses; review them before sharing.

### Development settings

For testing there are two environment variables:

- `VIDEOCASTER_THROTTLE_KBPS` - slows the media server down, to try weak connections.
- `VIDEOCASTER_STREMIO_SUBS`, `VIDEOCASTER_CINEMETA`, `VIDEOCASTER_OS_API` - point the subtitle
  search at other servers (e.g. local stand-ins).

Built with [PySide6](https://doc.qt.io/qtforpython-6/), [pychromecast](https://github.com/home-assistant-libs/pychromecast),
[pyatv](https://pyatv.dev), [NumPy](https://numpy.org), [FFmpeg](https://ffmpeg.org) with
[Chromaprint](https://acoustid.org/chromaprint), the
[Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver); subtitles from [OpenSubtitles](https://www.opensubtitles.com),
through [Stremio](https://www.stremio.com)'s add-ons or the [OpenSubtitles.com API](https://opensubtitles.stoplight.io).
