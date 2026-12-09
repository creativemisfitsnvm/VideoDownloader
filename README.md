<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="app/logo-dark.png">
    <img src="app/logo.png" alt="Misfit Downloader" width="260">
  </picture>
</p>

# Misfit Downloader

Paste video links and you get two things:

- **The original** at the highest quality the site offers (via [yt-dlp](https://github.com/yt-dlp/yt-dlp)).
- **An edit-ready MP4** (H.264 + AAC, constant frame rate, same resolution and frame rate) that drops straight into DaVinci Resolve, After Effects or Premiere. You don't need Handbrake anymore.

It works with YouTube, Vimeo, X/Twitter, Instagram, TikTok, Facebook, Reddit and [about 1,800 other sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).

<p align="center"><img src="docs/screenshot.png" alt="Misfit Downloader window" width="620"></p>

## Install (one time)

1. Download **[Install.bat](https://raw.githubusercontent.com/creativemisfitsnvm/VideoDownloader/main/Install.bat)**. If it opens as text, right-click the link and choose **Save link as...**
2. Double-click `Install.bat`. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.
3. Wait while it downloads its tools (about 200 MB, one time only).

Or paste this into PowerShell:

```powershell
irm https://raw.githubusercontent.com/creativemisfitsnvm/VideoDownloader/main/install.ps1 | iex
```

Installation doesn't need admin rights. It adds a **Misfit Downloader** shortcut to your Desktop and Start menu, and it appears in **Settings > Apps > Installed apps**.

## Use

1. Open **Misfit Downloader**.
2. Paste one or more links, one per line, then click **Add to queue**.
3. Keep adding links whenever you like, even while others are downloading or converting.

Downloading and converting run at the same time: while one video is being made edit-ready, the next one is already downloading. The **Queue** list shows each video's status, such as Waiting, Downloading 45%, Converting 30%, Done or Failed. In the list you can:

- double-click a finished file to show it in its folder
- select a video and click **Cancel selected**, or click **Cancel all**
- click **Clear finished** to tidy up the list

A conversion is saved under a temporary `.converting.mp4` name until it's done, so a cancelled or failed conversion never leaves a half-made file behind.

Your files go to **Downloads\Misfit Downloader** by default:

- `Misfit Downloader\`: edit-ready MP4s for your editor.
- `Misfit Downloader\Originals\`: untouched downloads.

To save somewhere else, click **Change...** next to **Save to** and pick a folder, such as a project folder or a shared drive. Your choice is remembered, and **Use default** switches back. Links already in the queue keep the folder they were added with.

Options:

- **Dark / light mode:** the sun/moon button at the bottom switches themes. Dark is the default, and your choice is remembered.
- **Make edit-ready MP4:** turn this off to keep only the original download.
- **Keep original download:** turn this off to delete the original once its edit-ready copy is made.

## Updates are automatic

Every time the app opens, it checks this repo for a newer version, and it checks again every 12 hours if left open. The repeat check only runs while nothing is downloading and the links box is empty. It also:

- restarts itself on the new version if anything changed, and carries over any links you typed
- updates **yt-dlp** once a day, since sites change often
- checks once a week for a new **node** LTS release, and for an **ffmpeg** build if the installed one is more than 30 days old

Click **Check for updates** at the bottom of the window to check right away. That check skips the daily and weekly timers.

Tool updates are all-or-nothing. If a file is in use or a download fails, the old tools stay in place and the update is retried next time.

If a tool goes missing, delete `%LOCALAPPDATA%\VideoDownloader\bin` and reopen the app. It downloads the tools again.

## Uninstall

Go to **Settings > Apps > Installed apps > Misfit Downloader > Uninstall**, or **Start menu > Misfit Downloader > Uninstall Misfit Downloader**. Your downloaded videos are kept.

## Notes

- **HDR videos** are tone-mapped to standard (SDR) color in the edit-ready copy so they don't look washed out.
- **Speed:** on PCs with an NVIDIA graphics card, edit-ready copies are made on the card, which is about 4x faster for 4K HDR. Any graphics card with Vulkan support also tone-maps HDR on the card. Other PCs use the CPU. If a graphics card conversion ever fails, it automatically retries on the CPU. Long 4K videos still take a while, and the progress bar shows how far along it is.
- **Vimeo** links are downloaded through Vimeo's embed player, because Vimeo's website now requires a login. Public and unlisted videos work. Private videos, login-only videos and videos with embedding turned off don't.
- **Long titles** are shortened to 150 characters in file names, with the video ID kept at the end, because Windows can't save longer names. Facebook captions are the usual cause. The "11K views · 121 reactions |" prefix Facebook adds is removed too.
- **Private or login-only videos** (private Instagram, members-only content and similar) won't download.
- **DRM services** such as Netflix, Disney+ and Prime Video are not supported.

## For maintainers

```
Install.bat               one-time installer (runs install.ps1 from GitHub)
install.ps1               bootstrap: downloads the repo, runs app/update.ps1 -Install
app/VideoDownloader.ps1   the app window (WPF); shortcuts point here
app/make-edit-ready.ps1   ffmpeg re-encode to H.264/AAC MP4 (also usable from the command line)
app/update.ps1            pulls app/* from this repo, installs/updates tools,
                          creates shortcuts, registers in Installed apps
app/uninstall.ps1         removes the app, shortcuts and Installed apps entry
app/logo.ico, logo.png    app icon and header logo
app/version.txt           version shown in the app and in Installed apps
docs/screenshot.png       README screenshot
```

- **Shipping a change:** edit files in `app/`, bump `app/version.txt`, and push to `main`. Everyone gets the change the next time they open the app.
- **Shortcut changes:** if you change how shortcuts are made, bump `$ShortcutsVersion` in `app/update.ps1` so every PC re-creates them once.
- **Encoding settings:** these are at the top of `app/make-edit-ready.ps1`:
  - `$EditReadyUseGpu`: use the graphics card (on by default)
  - `$EditReadyNvencCq`: NVIDIA quality, 20 by default
  - `$EditReadyCrf`: CPU quality, 16 by default
  - `$EditReadyPreset`: CPU speed, `medium` by default
- **Screenshot:** run `powershell -STA -File app\VideoDownloader.ps1 -Screenshot docs\screenshot.png` to regenerate it.
- **Keep scripts ASCII-only.** Windows PowerShell 5.1 misreads non-ASCII characters in files without a BOM.
- **Tools** are downloaded from official sources and verified against their published SHA-256 checksums:
  - yt-dlp: [yt-dlp/yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases)
  - ffmpeg: [yt-dlp/FFmpeg-Builds](https://github.com/yt-dlp/FFmpeg-Builds/releases), the win64 GPL shared build
  - node: [nodejs.org](https://nodejs.org/dist/), current LTS `node.exe`, used as yt-dlp's JavaScript runtime
