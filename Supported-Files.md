# Supported Files

MediaCockpit decides by the **extension** of the file name, ignoring capital letters: `Holiday.MP4` and `holiday.mp4` are
the same. It never looks into a file to find out what it is. A file with another extension is not listed at all.

| Kind | Extensions | Shown as |
|---|---|---|
| **Pictures** | `.jpg` `.jpeg` `.png` | Thumbnail |
| **Videos** | `.avi` `.divx` `.f4v` `.flv` `.m4v` `.mkv` `.mov` `.mp4` `.mpeg` `.mpg` `.mts` `.vob` `.wmv` `.asf` `.stream` `.webm` | Film icon and name |
| **Recordings and discs** | `.ts` `.trp` `.m2ts` `.ifo` `.iso` `.img` `.bdmv` | Film icon and name |
| **Songs** | `.mp3` `.wma` | Loudspeaker icon and name |
| **Playlists** | `.m3u` | Document icon and name |

## What is not listed

- Everything else: for example `.bmp`, `.gif`, `.webp`, `.heic` and raw camera formats as pictures, and `.ogg`, `.flac`,
  `.m4a`, `.wav` and `.aac` as music.
- Files whose name starts with a dot.
- Files whose name ends in `.thumbnail` or `.transformed` before the extension (the files MediaCockpit makes itself, see
  [Pictures](Pictures#files-next-to-your-pictures)), and files whose name ends in `backdrop`.

If a file you expect is not shown, check the extension first, then see [Troubleshooting](Troubleshooting).

## What is played

- **Pictures** and **videos** can be part of a [slideshow](Slideshows).
- **Songs** are played by the [music player](Music-Player), or as background music in a slideshow.
- A **video** is handed to Enigma2 to play. Whether it plays depends on the codecs of your box. DVD and Blu-ray
  entries (`.ifo`, `.iso`, `.img`, `.bdmv`) need the matching Enigma2 support on the box.
- A **playlist** is read, not played; its entries are what counts. See [Playlists](Playlists).
