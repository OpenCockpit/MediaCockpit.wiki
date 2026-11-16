# Supported Files

MediaCockpit decides by the **extension** of the file name, ignoring capital letters: `Holiday.MP4` and `holiday.mp4` are
the same. It never looks into a file to find out what it is. A file with another extension is not listed at all.

| Kind | Extensions | Shown as |
|---|---|---|
| **Pictures** | `.jpg` `.jpeg` `.png` `.bmp` `.gif` | Thumbnail |
| **Videos** | `.avi` `.divx` `.f4v` `.flv` `.m4v` `.mkv` `.mov` `.mp4` `.mpeg` `.mpg` `.mts` `.vob` `.wmv` `.asf` `.stream` `.webm` | Film icon and name |
| **Recordings** | `.ts` `.trp` `.m2ts` | Film icon and name |
| **Songs** | `.mp3` `.wma` `.flac` `.ogg` `.oga` `.opus` `.m4a` `.aac` `.wav` | Loudspeaker icon and name |
| **Playlists** | `.m3u` | Document icon and name |

## What is not listed

- Everything else: for example `.webp`, `.heic` and raw camera formats as pictures, and `.mid` or `.ape` as music.
- Disc images and DVD or Blu-ray indexes (`.iso`, `.img`, `.ifo`, `.bdmv`). MediaCockpit plays with the standard Enigma2
  movie player and does not use a DVD or Blu-ray player.
- Files whose name starts with a dot. That includes the order file `.mediacockpit_order` of a folder.
- Files whose name ends in `.thumbnail` or `.transformed` before the extension (the files MediaCockpit makes itself, see
  [Pictures](Pictures#files-next-to-your-pictures)), and files whose name ends in `backdrop`.
- Files and folders on the [blacklist](Cache-and-Loading#the-blacklist): by default `*.del` (deleted folders and
  pictures), `*.org` and `*.orig` (the backups of edited pictures) and `.@__thumb` (a NAS thumbnail folder). You can
  add your own patterns.

If a file you expect is not shown, check the extension first, then see [Troubleshooting](Troubleshooting).

**After an update** that adds file types, load your folders into the cache again: files of the new types are not in
the cache yet, and MediaCockpit does not scan at start-up (see [Cache and Loading](Cache-and-Loading)).

## What is played

- **Pictures** and **videos** can be part of a [slideshow](Slideshows). A `.bmp` or a `.gif` is converted for the
  screen; an animated GIF shows its first picture only.
- **Songs** are played by the [music player](Music-Player), or as background music in a slideshow.
- A **video** is handed to Enigma2 to play. Whether it plays depends on the codecs of your box. Videos in a codec that
  the box cannot decode at all (MJPEG, Theora, AV1, ProRes, DV and a few old ones) are converted on the fly by `ffmpeg`,
  see [Movies](Movies#playing-a-video).
- Whether a **song** plays depends on the audio support of your box in the same way. Common formats such as `.mp3`,
  `.flac`, `.ogg` and `.m4a` normally work.
- A **playlist** is read, not played; its entries are what counts. See [Playlists](Playlists).
