Video Caster 0.4.0 for Windows.

**If you have 0.3.5 to 0.3.10:** it offers this version by itself - 0.3.7 and later with a Windows notification, all of them with a bar in the window. 0.3.8 and later ask every time they open; 0.3.5 to 0.3.7 at most once a day, so it can take until the next day there. *About Video Caster* → *Check for updates* checks right away. **If you have 0.3.3 or 0.3.4:** install it by hand once; their update check can fail.

## Downloads

- **VideoCaster-Setup.exe**: recommended. Includes Python, FFmpeg, FFprobe and Chromaprint. Installs shortcuts and an uninstaller, with optional firewall rules for private local networks and an optional virtual display when installed for all users. Installing over an earlier version keeps your playlists, watch progress and settings.
- **VideoCaster.exe**: portable app with Python included. Install FFmpeg and FFprobe separately, or place them beside the executable or in `ffmpeg\bin` next to it.
- **SHA256SUMS.txt**: checksums for both Windows downloads.

Windows 10 or 11, 64-bit. Keep the PC and TV on the same network. The binaries are unsigned, so Windows may ask for confirmation.

## What's new

- **Play a link.** A video doesn't have to be on the PC anymore: paste its link into the window (Ctrl+V), drag it from the browser, or right-click the playlist and choose *Add a link...*. A video file on the web, on a NAS or a media server, an HLS stream (`.m3u8`) or a live channel. The video goes from the link through the PC to the TV, so links only the PC can reach work too.
- It gets the same treatment as a file: MP4 links the TV can play go as they are (skipping with the TV remote works), anything else is converted while it plays, with Dolby passthrough, and a full-quality copy is made in the background so the TV remote can skip anywhere. Live streams play live.
- **From Stremio:** choose *M3U Playlist* as Stremio's external player. The installer adds Video Caster to *Open with* for playlist files (`.m3u`, `.m3u8`); choose it once with *Always*. The stream joins the playlist, with its name when Stremio gives one - also when Video Caster is already open. Stremio must stay open while it plays.
- Playlist files can also be dropped on the window or picked with *Add videos...*.
- For links, Video Caster doesn't read ahead over the network: no preview pictures, *Possible Next*, *Up next* or *Skip intros*. *Find subtitles online* searches by the video's name; subtitles found that way are kept for the link. Subtitles inside a linked video are marked *(downloads the video first)*.
- Paid streaming services (Netflix, VTM GO, VRT MAX, Streamz, ...) protect their videos and can't be played this way - use their own cast button or app on the TV.
- Also fixed: AAC sound from MPEG-TS sources (`.ts` files, live channels) stopped a repackaged stream after a few seconds.

Tested on the PC with a local stand-in for web servers and for Stremio (byte ranges, a link without a file extension, conversion to HLS, a live channel, the background copy, a second start handing over a playlist file), and all earlier tests. Not yet tried with Stremio itself.

0.3.10 brought one window: starting Video Caster while it's already open brings the open window forward. 0.3.9: the check for a new version runs only when Video Caster opens. 0.3.7: Video Caster starts again by itself after an update, and a Windows notification for a new version.

The installer contains the Gyan FFmpeg 9.1 full build. Its GPLv3 license, build configuration, and upstream source reference are included under `ffmpeg` in the installation directory. See the [FFmpeg build provider](https://www.gyan.dev/ffmpeg/builds/) and [corresponding FFmpeg source commit](https://github.com/FFmpeg/FFmpeg/commit/74e4393595). The Virtual Display Driver's license (MIT) is installed as `licenses\VirtualDisplayDriver-LICENSE.txt`.
