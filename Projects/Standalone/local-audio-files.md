---
type: project
group: Standalone
status: implemented
stack:
  - Python
  - JavaScript
  - yt-dlp
  - FFmpeg
  - 7-Zip
aliases:
  - Offline playlist audio archive and player
tags:
  - project/standalone
  - tech/python
  - tech/yt-dlp
  - tech/ffmpeg
  - tech/7zip
  - tech/indexeddb
  - tech/web-audio
source: LOCAL_AUDIO_README
---
# local-audio-files

> [!abstract] Summary
> This project keeps a personal offline copy of audio from online playlists. It has three jobs. It downloads audio, archives it as an encrypted split zip, and plays it in a browser. The player needs no server and no build step.

## Lineage and related

- [[GitHub Projects Index]]: this project has no hub. The index lists all projects.
- Related concepts: [[yt-dlp]] (download), [[Split Archive Volumes]] (backup), [[IndexedDB]] (player storage).

## Purpose

Personal offline copy of audio from online playlists. Three jobs: download, archive as encrypted split zip, play in a browser with no server and no build step.

## Architecture

The parts share no code. They share only the folder `music/`. The player does not read `music/`. The user adds files to the player by hand.

| Part | Type | Role |
| --- | --- | --- |
| `download.py` | Python script | Downloads audio into `music/` |
| `backup.py` | Python script | Archives `music/` into `data/` |
| `index.html` | Single-file web page | Plays audio in a browser |
| `pseudo.txt` | Notes | Redesign plan for the player (not code) |

File layout. Git ignores `.venv/`, `music/`, `.env`, `pseudo.txt`, `music2/`, `data/` (from `.gitignore`).

```
local-audio-files/
  download.py
  backup.py
  index.html
  pseudo.txt
  requirements.txt
  .env            KEY=<password>
  music/          downloaded M4A files
  data/           music.zip.001, music.zip.002, ...
```

## Data flow

```mermaid
flowchart LR
    U["Playlist URL"] --> Y["yt-dlp: m4a/bestaudio/best"]
    Y --> F["FFmpegExtractAudio: M4A 128 kbps"]
    F --> M["music/"]
    M --> B["backup.py"]
    B --> Z["7z: zip, AES256, 99 MiB volumes"]
    Z --> D["data/music.zip.001 ..."]
    M -. "user adds files by hand" .-> P["index.html player"]
```

## Key modules

### download.py

This script uses [[yt-dlp]] to fetch the audio.

```python
# download.py
PLAYLIST_URL = "<playlist url>"

opts = {
    "format": "m4a/bestaudio/best",
    "outtmpl": "music/%(title)s.%(ext)s",
    "windowsfilenames": True,
    "ignoreerrors": True,
    "keepvideo": False,
    "cookiesfrombrowser": ("<browser>",),
    "postprocessors": [{
        "key": "FFmpegExtractAudio",
        'preferredcodec': 'm4a',
        "preferredquality": "128",     # kbps
        "nopostoverwrites": True,      # skip conversions that already exist
    }],
}

with YoutubeDL(opts) as ydl:
    #ydl.download([URLS])
    ydl.download([PLAYLIST_URL])
```

To download single videos, fill the commented `URLS` list and call `ydl.download(URLS)`.

```mermaid
flowchart TD
    A["PLAYLIST_URL"] --> B["YoutubeDL(opts).download"]
    B --> C{"Item available?"}
    C -->|"no: ignoreerrors"| D["Skip item"]
    C -->|yes| E["Fetch best audio, cookies from browser profile"]
    E --> F{"Output file exists?"}
    F -->|"yes: nopostoverwrites"| G["Skip conversion"]
    F -->|no| H["FFmpeg: M4A 128 kbps"]
    H --> I["music/title.m4a"]
```

### backup.py

This script writes [[Split Archive Volumes]] with 7-Zip.

```python
# backup.py
base = Path(__file__).resolve().parent
env = (base / ".env").read_text().splitlines()
key = next(
    line.split("=", 1)[1].strip().strip("'\"")
    for line in env
    if line.startswith("KEY=")
)

output_dir = base / "data"
output_dir.mkdir(parents=True, exist_ok=True)

# Completely clear out any old files in the data directory
for existing_file in output_dir.iterdir():
    if existing_file.is_file():
        existing_file.unlink()

subprocess.run(
    [
        r"<path to 7z executable>",
        "a",
        "-tzip",
        str(output_dir / "music.zip"),
        str(base / "music"),
        f"-p{key}",
        "-mem=AES256",
        "-v99m",
        "-y",
    ],
    check=True,
)
```

```mermaid
flowchart TD
    A["Read KEY from .env"] --> B["Create data/ if missing"]
    B --> C["Delete every file in data/"]
    C --> D["7z a -tzip, AES256, -v99m"]
    D --> E["data/music.zip.001"]
    D --> F["data/music.zip.002 ..."]
    D --> G["check=True: raise error if 7z fails"]
```

| Item | Value |
| --- | --- |
| Volume size | 99 MiB = 103,809,024 bytes. The last volume holds the remainder. |
| Reason | Stay under hosts with a 100 MB file limit. |
| Format | Plain zip with AES-256. Not a solid archive. |
| Restore | Put all volumes in one folder. Open the `.001` file with 7-Zip. |

### index.html

One file. Inline CSS and JavaScript. No dependencies. Only browser APIs. The page stores audio in [[IndexedDB]].

```mermaid
flowchart LR
    subgraph IN["Input methods"]
        I1["File picker"]
        I2["Folder picker"]
        I3["Drag and drop"]
        I4["Paste"]
        I5["Capture input"]
        I6["File System Access picker"]
        I7["URL fetch"]
        I8["MediaRecorder"]
    end
    IN --> ADD["add()"]
    ADD --> IDB[("IndexedDB: audio-demo / files")]
    ADD --> T["tracks array with object URLs"]
    T --> PICK["pick(i)"]
    PICK --> AUD["audio element"]
    PICK --> LS[("localStorage: audio-demo")]
    AUD --> VIZ["AnalyserNode: live bars"]
    T --> AN["Analyze: decodeAudioData, waveform"]
    IDB -. "restore on start" .-> T
    LS -. "restore on start" .-> PICK
```

Storage schema:

```js
// index.html
const KEY = 'audio-demo';
const AUDIO = /\.(mp3|wav|ogg|oga|opus|m4a|aac|flac|weba|webm)$/i;
let db, tracks = [], cur = -1;                       // tracks: { id, file, url }

const r = indexedDB.open(KEY, 1);
r.onupgradeneeded = () => r.result.createObjectStore('files', { keyPath: 'id', autoIncrement: true });

// localStorage[KEY] (written by save())
JSON.stringify({
  id: tracks[cur].id, time: a.currentTime, volume: a.volume, muted: a.muted, rate: a.defaultPlaybackRate })
```

Library entry point. Every input method calls `add()`:

```js
// index.html
async function add(files) {                          // every input method ends up here
  for (const file of [...files].filter(f => f.type.startsWith('audio/') || AUDIO.test(f.name))) {
    try {
      const id = await req(store('readwrite').add({ file }));
      tracks.push({ id, file, url: URL.createObjectURL(file) });
    } catch (e) { alert('Could not save ' + file.name + ' (storage full or blocked?)'); }
  }
  navigator.storage?.persist?.();                    // ask the browser not to evict our data
  render(); quota();
  if (cur < 0 && tracks.length) pick(0);
}

function pick(i, play) {
  cur = i; a.src = tracks[i].url;
  ...
  if (play) a.play();
  save(); render();
}
```

Track stepping and Media Session:

```js
// index.html
function step(n) {
  if (!tracks.length) return;
  let i = (cur + n + tracks.length) % tracks.length;
  if ($('shuffle').checked && tracks.length > 1) while ((i = Math.floor(Math.random() * tracks.length)) === cur);
  pick(i, true);
}
$('next').onclick = () => step(1);
$('prev').onclick = () => step(-1);
a.onended = () => step(1);                           // (does not fire while loop is on)

if ('mediaSession' in navigator) {
  navigator.mediaSession.setActionHandler('previoustrack', () => step(-1));
  navigator.mediaSession.setActionHandler('nexttrack', () => step(1));
}
```

Live visualizer. The page creates the audio graph on the first `play` event, because browsers need a user gesture. One media element allows one source node.

```js
// index.html
let ctx, an;
a.onplay = () => {
  if (!ctx) {
    ctx = new AudioContext(); an = ctx.createAnalyser(); an.fftSize = 128;
    ctx.createMediaElementSource(a).connect(an); an.connect(ctx.destination);   // once per element
    const g = $('viz').getContext('2d'), d = new Uint8Array(an.frequencyBinCount);
    (function loop() {
      requestAnimationFrame(loop); an.getByteFrequencyData(d); g.clearRect(0, 0, 300, 60);
      d.forEach((v, i) => g.fillRect(i * 300 / d.length, 60 - v * 60 / 255, 3, v * 60 / 255));
    })();
  }
  ctx.resume();
};
```

Static waveform. The "Analyze" button decodes the whole file. For each pixel column it takes the minimum and maximum sample of channel 0:

```js
// index.html
const b = await c.decodeAudioData(await f.arrayBuffer());
...
const g = $('wave').getContext('2d'), s = b.getChannelData(0), k = Math.floor(s.length / 300) || 1;
g.clearRect(0, 0, 300, 60);
for (let x = 0; x < 300; x++) {
  let lo = 1, hi = -1;
  for (let i = 0; i < k; i++) { const v = s[x * k + i] || 0; lo = Math.min(lo, v); hi = Math.max(hi, v); }
  g.fillRect(x, 30 + lo * 30, 1, Math.max(1, (hi - lo) * 30));
}
```

Playback controls (all use the `audio` element API):

```js
// index.html
$('vol').oninput = e => a.volume = e.target.value;
$('mute').onchange = e => a.muted = e.target.checked;
$('loop').onchange = e => a.loop = e.target.checked;
$('pitch').onchange = e => a.preservesPitch = e.target.checked;
$('rate').onchange = e => a.defaultPlaybackRate = a.playbackRate = +e.target.value;  // "default" survives track changes
$('seek').oninput = e => a.currentTime = e.target.value;
```

Startup restores the library, then the last track, position, volume and speed:

```js
// index.html
(await req(store('readonly').getAll())).forEach(r => tracks.push({ id: r.id, file: r.file, url: URL.createObjectURL(r.file) }));
const s = JSON.parse(localStorage.getItem(KEY) || '{}'), i = tracks.findIndex(t => t.id === s.id);
a.volume = s.volume ?? 1; a.muted = !!s.muted;
a.defaultPlaybackRate = a.playbackRate = s.rate ?? 1; $('rate').value = a.playbackRate;
if (tracks.length) pick(Math.max(i, 0));
if (i >= 0) a.currentTime = s.time;
```

Other facts:

| Item | Detail |
| --- | --- |
| Speed select | 0.5, 0.75, 1, 1.25, 1.5, 2 |
| Format table | `canPlayType` for MP3, WAV, Ogg Vorbis, Opus (Ogg and WebM), AAC/M4A, FLAC, AIFF |
| Hidden buttons | File System Access picker (`showOpenFilePicker`) and microphone record. The page hides each where the browser lacks the API. |
| URL load | `fetch`. The server must allow CORS. |
| Clear library | Empties the store, revokes object URLs, removes the `localStorage` key. |

### pseudo.txt

Plan for a player rewrite. The code in `index.html` does not implement it.

| Group | Items |
| --- | --- |
| Fixes | `play()` error handling, previous-track history stack, repeat modes (off, all, one), recursive folder drop, duplicate check on name, size and modified time |
| Features | Play-next queue, A-B loop, bookmarks, sleep timer, named playlists with M3U and JSON export, keyboard shortcuts, 10-band equalizer, more visualizer modes, level meters |
| Removals | Microphone recorder, capture input |

### requirements.txt

Pins the Python packages. The direct dependency is `yt-dlp`. FFmpeg is also required. It is not a Python package.

## Design decisions

| Decision | Reason |
| --- | --- |
| M4A at 128 kbps | M4A plays in all major browsers. Small archive. Quality is below the source. |
| Audio only, `keepvideo` false | Saves disk space. |
| `ignoreerrors` | One removed or private item does not stop a long run. |
| Delete `data/` before archive | No stale volumes remain. Cost: a failed run leaves no backup. |
| Password in `.env` | The code holds no secret. Git ignores `.env`. |
| 99 MiB volumes | Under common 100 MB upload limits. |
| 7-Zip as subprocess | The Python standard library cannot write split, AES-encrypted zip files. |
| Plain zip | M4A is already compressed. |
| Single-file player | No server, no bundler, no install. |
| Blobs in IndexedDB | `localStorage` is too small for audio. |
| One entry point `add()` | All input methods share one filter and one storage path. |
| Small state in `localStorage` | Position and volume are small key-value data. |

## Setup and run

Requirements: Python 3, the packages in `requirements.txt`, FFmpeg on the system path, 7-Zip and a `.env` file with `KEY=<password>` (both for `backup.py` only), and a modern browser.

```
pip install -r requirements.txt
python download.py     # edit PLAYLIST_URL first. Output: music/
python backup.py       # Output: data/
```

To play audio, open `index.html` in a browser.

> [!success] Lessons learned
> - A split, encrypted archive is a simple way to move a large media library. The 7-Zip command line does the hard work.
> - Clearing the output folder first removes the old backup before the new one exists. Write to a temporary folder, then swap.
> - Hardcoded values (playlist URL, 7-Zip path, browser name) block reuse. Command line arguments or a config file would fix this.
> - Browser APIs give a lot without libraries: IndexedDB, Web Audio, Media Session.
> - One media element allows one source node. Browsers need a user gesture before audio starts.
> - A written plan in `pseudo.txt` before coding helped to separate fixes from new features.

## Concepts

- [[yt-dlp]]
- [[Split Archive Volumes]]
- [[IndexedDB]]
