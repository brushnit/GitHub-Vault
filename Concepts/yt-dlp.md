---
type: concept
aliases: []
tags:
  - concept
  - audio
---
# yt-dlp

> [!note] General background
> This definition is general background. It is not taken from the project source.

yt-dlp is a command line program and Python library. It downloads audio and video from online sites and playlists. It can pass the downloaded media to FFmpeg for conversion.

## Used in

- [[local-audio-files]]: `download.py` calls `YoutubeDL(opts)` and downloads one playlist URL.
  - Format selector: `m4a/bestaudio/best`.
  - Output template: `music/%(title)s.%(ext)s`, with `windowsfilenames` true.
  - `ignoreerrors` true: one removed or private item does not stop a long run.
  - `keepvideo` false: audio only, to save disk space.
  - `cookiesfrombrowser`: reads cookies from a browser profile.
  - Post-processor `FFmpegExtractAudio`: codec `m4a`, quality 128 kbps, `nopostoverwrites` true to skip existing conversions.
  - FFmpeg is required. It is not a Python package.
