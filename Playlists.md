# Playlists

A playlist is a plain text file with the extension `.m3u` that lists pictures, videos and songs from anywhere on your
disks. MediaCockpit shows it like a folder, and a slideshow can run through it. This is the way to show files from
several folders together.

You can write playlists on a PC (any text editor) or with a media program that saves `.m3u`, or make and change them in
MediaCockpit itself, see [Editing a playlist](#editing-a-playlist).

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
| `http://...` or any other address | A stream. MediaCockpit plays files only: it is shown as an [unavailable entry](#unavailable-entries) |

Spaces at the beginning and the end of a line are removed. The file can be UTF-8 (with or without a byte order mark)
and have Windows or Unix line ends. A file that is listed twice appears only once.

## What is shown

The playlist is opened like a folder (**OK** on it). Its entries appear in the order of the file; a playlist is never
sorted, and its entries cannot be moved with **PREVIOUS** / **NEXT**. The first tile is the parent tile: **OK** on it,
or the **EXIT** or **TEXT** key, goes back to the folder of the `.m3u` file with the cursor on it.

![Inside a playlist: pictures, videos and a song](mdc5.jpg)

**PLAY** on the playlist tile, or on any entry in it, starts the slideshow of the list (folders in it are included with
everything in them, see [Folders in a playlist](#folders-in-a-playlist)). Videos play in between the
pictures, and the songs play as [background music](Music-Player#background-music-in-a-slideshow). A playlist with
only songs opens the music player.

## Unavailable entries

An entry that cannot be used is **not dropped**: it is shown as a tile marked *unavailable*, so that you can see that
something is wrong with the list. The header says *Unavailable* instead of *File* while the cursor is on it. This
happens when

1. the file **does not exist** (check the path, and the case of the letters: Linux is case sensitive), or
2. the line is a **stream** address.

On an unavailable tile **OK** shows the message *The file is not available.* *Delete* in the menu does nothing, and the
slideshow and the music player skip it.

### Folders in a playlist

A line may also name a **folder**. It is shown as a folder tile, and in a slideshow it stands for **everything in the
folder and below it**, the same as **PLAY** on a folder in the tile screen (see [Slideshows](Slideshows#starting-a-slideshow)):
at the place of the line in the playlist the slideshow shows the pictures and videos of that folder, subfolders first,
and the songs in it play as background music. A folder that is not in the cache (it was never loaded) has nothing to show;
load it first.

## Files that are not in the cache yet

MediaCockpit shows only files that are in its cache (see [Cache and Loading](Cache-and-Loading)), but a playlist adds
its own files: when you open it, the files that exist and are not in the cache yet are read from the disk and added, up
to 50 at a time (every one needs its camera data read and a thumbnail made, which takes time). If more are missing, a
message tells how many: *N entries of the playlist are not in the cache yet. Open the playlist again to add more, or
load their directory with the yellow key.* Open the playlist again, or load the folders (put the cursor on one of their
files and press **YELLOW**; for a whole favorite choose *This directory and all its subdirectories*).

A file of a type that MediaCockpit does not support (see [Supported Files](Supported-Files)) is added and shown too, but
it cannot be opened.

The playlist file itself must be in the cache: if a new `.m3u` does not appear in its folder, load the folder.

## Editing a playlist

All of it is done in the tile screen, and changes the `.m3u` file itself.

| Do | How |
|---|---|
| **Add a file** | Select a picture, a video or a song, press **MENU**, choose *Add to playlist*. A list of all playlists in the cache opens; choose one, or *New playlist...* and type a name. A new playlist is made in the folder of the file (`Name.m3u`) and appears there at once |
| **Remove an entry** | Open the playlist, select the entry, **MENU**, *Remove from playlist*. Only the line is removed, the file stays. The cursor goes to the next entry |
| **Move an entry** | Open the playlist, select the entry, press **PREVIOUS** (one place backward) or **NEXT** (one place forward). The order of the playlist is the order of its file, so the file is rewritten |

- The list of playlists starts on the playlist that a file was added to **last time** (it is remembered, also after a
  restart), so you can add file after file to the same one with **MENU**, *Add to playlist*, **OK**. If there is none, it
  starts on the playlist that is shown.
- A file that is added gets a **relative** path when it is below the folder of the playlist, otherwise an absolute one.
  A file that is in the playlist already is not added twice (a message says so).
- Comment lines (`#EXTM3U`, `#EXTINF:...`) stay with their entry. Blank lines are dropped.
- A line that is listed more than once is shown once. Removing it removes all of its lines. Moving it keeps the first one.
- Unavailable entries (lines that point to nothing) can be moved and removed in the same way.
- If the playlist cannot be written (a read-only disk or share), a message says so and nothing changes.
- *Delete* in the menu deletes the **file** (or folder) itself, not the line of the playlist.

## Tips

- Put the playlists of a favorite into one folder, for example `playlists`, and use relative paths. The folder tree
  can then be moved or copied to another disk without editing the lists.
- A playlist can mix everything: pictures, videos and songs. In a slideshow the pictures and videos are shown in the
  order of the file, and the songs play in random order in the background.
- To check a playlist, open it: the number of tiles (without the parent tile) is the number of different lines. Tiles
  marked *unavailable* are the lines that do not point to a usable file.
