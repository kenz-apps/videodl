# Video Downloader (Android)

A small Android app that downloads video or audio from the platforms supported by
[yt-dlp](https://github.com/yt-dlp/yt-dlp).

- Paste a link
- Pick a quality: 1080p, 720p, 480p, best available, or audio only (mp3)
- Files are saved to the phone's Downloads folder
- Watermark-free wherever the platform itself serves a clean copy (TikTok, Instagram,
  Facebook, X, YouTube). Platforms that burn the watermark into the video can't be
  cleaned by downloading.

## Builds

Every push to `main` builds the APK on GitHub Actions and publishes it under
[Releases](../../releases).

## Source

`src.tgz` holds the Gradle project; the workflow unpacks it and runs
`gradle assembleRelease`.

## Credit

Developed by Ahmed Esmail.
