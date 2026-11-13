# Playlists

A playlist is a plain text file with the extension `.m3u` that lists pictures, videos and songs from anywhere on your
disks. MediaCockpit shows it like a folder, and a slideshow can run through it. This is the way to show files from
several folders together.

MediaCockpit reads playlists but does not edit them. Write them on a PC (any text editor) or with a media program that
saves `.m3u`, and copy them to the box.

![A folder with playlists](mdc4.jpg)

## The format

One entry per line:

```
# the pictures
../pictures/landscapes/01_Tree.jpg
../pictures/landscapes/02_Valley.jpg

# a video
/media/hdd/video/holiday.mp4

# a song for the background
../audio/Moonlight_Sonata.mp3
```

| Line | Meaning |
|---|---|
| Empty line | Ignored |
| `# text` | Comment, ignored. `#EXTM3U` and `#EXTINF:...` lines of the extended format are ignored too |
| A path that starts with `/` | An absolute path on the box |
| Any other path | Relative to the folder of the `.m3u` file. `..` goes up one folder |
| `file:///media/hdd/my%20video.mp4` | A `file://` address; `%20` and the other percent codes are decoded |
| `http://...` or any other address | A stream. **Skipped**: MediaCockpit plays files only |

Spaces at the beginning and the end of a line are removed. The file can be UTF-8 (with or without a byte order mark)
and have Windows or Unix line ends. A file that is listed twice appears only once.

## What is shown

The playlist is opened like a folder (**OK** on it). Its entries appear in the order of the file; a playlist is never
sorted. The first tile is the parent tile: **OK** on it, or the **PREVIOUS** key, goes back to the folder of the
`.m3u` file with the cursor on it.

![Inside a playlist: pictures, videos and a song](mdc5.jpg)

**PLAY** on the playlist tile, or on any entry in it, starts the slideshow of the list. Videos play in between the
pictures, and the songs play as [background music](Music-Player#background-music-in-a-slideshow). A playlist with
only songs opens the music player.

## Why an entry may be missing

An entry is dropped without a message when

1. the file **does not exist** (check the path, and the case of the letters: Linux is case sensitive),
2. the file is of a [type that MediaCockpit does not list](Supported-Files) (for example a `.bmp`, a `.gif` or an `.ogg`),
3. the line is a **stream** address, or
4. **the file is not in the cache yet.**

The last one is the one that surprises: MediaCockpit only shows files that are in its cache database, so every folder
that a playlist points to must have been loaded once. A playlist with ten pictures from a folder that was never
loaded shows only its videos and songs, if their folders were loaded. Load the folders (open each folder and press
**YELLOW** on one of its files, or **MENU** and *Load cache bookmark* for a whole favorite) and open the playlist
again. See [Cache and Loading](Cache-and-Loading).

The playlist file itself must be in the cache too: if a new `.m3u` does not appear in its folder, load the folder.

## Tips

- Put the playlists of a favorite into one folder, for example `playlists`, and use relative paths. The folder tree
  can then be moved or copied to another disk without editing the lists.
- A playlist can mix everything: pictures, videos and songs. In a slideshow the pictures and videos are shown in the
  order of the file, and the songs play in random order in the background.
- To check a playlist, open it: the number of tiles (without the parent tile) is the number of entries that count.
