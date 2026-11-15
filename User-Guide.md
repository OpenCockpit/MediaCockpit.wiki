# User Guide

This page describes the tile screen, the main screen of MediaCockpit. Every key is also listed on
[Keys and Buttons](Keys-and-Buttons), and the help screen of Enigma2 (**HELP**) shows the current keys inside the plugin.

## The screen

![Folders](mdc1.jpg)

- **Header.** The title *MediaCockpit*, then where you are: the page (`Seite: 1/1` = page 1 of 1) and the folder or
  playlist that is shown. The clock is on the right.
- **Tiles.** Five columns and three rows, 15 tiles per page in the standard skin. The tile with the cursor is a little
  larger and has a frame.
- **Footer.** The coloured keys with what they do right now, and on the right the other keys that work on this screen
  (**PLAY**, the key left of it for the parent folder, **INFO**, **HELP**, **MENU**, **0**).

### The tiles

| Tile | Looks like | **OK** | **PLAY** |
|---|---|---|---|
| **Parent folder** (`..`) | Arrow | Go up one folder | Start a slideshow at the next picture or video |
| **Folder** | Folder icon and name | Open the folder | Open the folder and start its slideshow |
| **Playlist** (`.m3u`) | Document icon and name | Open the playlist | Open the playlist and start its slideshow |
| **Picture** | Thumbnail | Show the picture, see [Slideshows](Slideshows#looking-at-single-pictures) | Start a slideshow at this picture |
| **Video** | Film icon and name (a thumbnail if there is one) | Play the video, see [Movies](Movies) | Start a slideshow at this video |
| **Song** | Loudspeaker icon and name | Open the [music player](Music-Player) | Slideshow with background music, or the music player if there is nothing to show |
| **Unavailable** (only in a playlist) | Marked tile with the name | Shows the message *The file is not available.* | Start a slideshow at the next entry |

![Pictures](mdc2.jpg)

A playlist is shown like a folder (see [Playlists](Playlists)):

![A playlist with pictures, videos and a song](mdc5.jpg)

A line of a playlist that does not point to a usable file appears as an *unavailable* tile.

The parent folder tile can be switched off in the [settings](Settings) (*Show parent directory tile*). The **EXIT** and **TEXT** keys go up one folder in any case.

## Moving around

| Key | Action |
|---|---|
| **UP**, **DOWN**, **LEFT**, **RIGHT** | Move the cursor. Hold the key to keep moving |
| **CHANNEL+** / **CHANNEL-** | Previous page / next page |
| **0** | Back to the first tile |
| **TEXT** | Up one folder |
| **PREVIOUS** / **NEXT** | Move the selected file one place backward / forward, see [Moving files](#moving-files) |
| **OK** | Open the tile |
| **EXIT** | Up one folder (the same as **TEXT**) |
| **RED**, **POWER** | Leave MediaCockpit |

The plugin remembers the folder you were in when you leave it. The next start opens there, unless
*Start with top level favorites* is on (it is on by default): then it starts with the list of your favorites.

## Favorites, bookmarks and home

The top level of MediaCockpit is the list of your **favorites**, also called bookmarks: the disks and folders that
MediaCockpit knows about. They are shown as folder tiles.

| Key | Action |
|---|---|
| **GREEN** (*Home*) | Go to the list of favorites |
| **BLUE** (*Bookmarks*) | Add or remove favorites. A folder chooser opens |

On the first run the favorites are the folders found in `/media` (`hdd`, `usb`, `mmc`, network mounts and so on).
Only what is below a favorite is loaded into the cache and shown. When you attach another disk, add its folder as a
favorite.

## The context menu

**MENU** opens a short list:

| Entry | Does |
|---|---|
| *Load cache directory* | Same as **YELLOW**: reload a folder, with or without its subdirectories (on a favorite: the whole favorite) |
| *Show load progress* | Same as **8** |
| *Delete file* | Delete the selected file, see [Deleting a file](#deleting-a-file) |
| *Add to playlist* | Add the selected file to a playlist, see [Playlists](Playlists#editing-a-playlist) |
| *Remove from playlist* | (only inside a playlist) Remove the selected entry from it |
| *Setup* | The [settings](Settings) |
| *About* | Version and licence |

How loading works and why you need it is explained in [Cache and Loading](Cache-and-Loading).

## Order of the tiles

Folders come first, then playlists, then pictures, videos and songs together in one sort order. The order is chosen
in the [settings](Settings) (*Sort*):

- **Name A-Z** or **Name Z-A** (the default is A to Z). Upper and lower case and accents are ignored, and numbers count
  by their value: `img2.jpg` comes before `img10.jpg`.
- **Date, oldest first** or **Date, newest first**. The date of a picture is the time it was taken (from the EXIF data,
  or the file date when it has none). The date of a video, a song or a playlist is the date of the file. Files with the
  same date are ordered by name.
- **Manual sort**, your own order, see [Moving files](#moving-files).

Turning the order around never moves the folders and playlists behind the files. A playlist keeps the order of its file,
it is never sorted. After an update, load a folder into the cache again to give its videos and songs their file date;
until then they have no date and are ordered by name.

## Moving files

You can put the files of a folder in your own order. Select a picture, a video or a song and press **PREVIOUS** (left
of **PLAY**) to move it one place backward, or **NEXT** (right of **PLAY**) to move it one place forward. The cursor
stays on the file. Press the key once for every place.

- The order is stored **in the folder**, in a small hidden text file `.mediacockpit_order` (one file name per line),
  and in the cache. So it is still there when the cache is rebuilt, and it goes along when you copy the folder.
- The **first move** switches *Sort* to *Manual sort* (a message tells you) and stores the order the files are shown
  in at that moment, so nothing else changes place.
- With *Manual sort* the order file is the only order. When you open a folder, files that are not in it yet (new ones) are
  **added at its end**, ordered by date and name among themselves, so the file always lists every file of the folder.
  Names of files that no longer exist stay in the file and do no harm.
- Only **files** can be moved: not folders, not the parent tile and not playlists. In a **playlist** the same keys move
  the entries (also unavailable ones), but there the playlist file is the order, see
  [Editing a playlist](Playlists#editing-a-playlist).
- A slideshow, the music player and the left / right keys of the information screen follow the manual order.
- If the folder cannot be written (a disk that is read-only or full), moving a file shows a message and the order stays as
  it was. New files are then shown at the end anyway (by date and name), only the order file does not know them.
- A file that you rename, or move to another folder, outside MediaCockpit loses its place: under its new name it is a new file and is added at the end.
- If you change `.mediacockpit_order` yourself, on a PC for example, load the folder with **YELLOW** so that
  MediaCockpit reads it (see [Cache and Loading](Cache-and-Loading)).

## Information about a tile

**INFO** opens the information screen of the selected picture, video or song. For a picture it shows the camera data;
see [Pictures](Pictures#the-information-screen). Inside the information screen **LEFT** and **RIGHT** show the
previous and the next entry.

## Deleting a file

**MENU** and *Delete file* delete the file under the cursor. It works on a file only (not on a folder, and not on an
unavailable tile of a playlist). It asks first: *Do you really want to delete the file?*

- For a **picture**, the picture and its thumbnail and rotated copy are deleted.
- For a **video, song or playlist**, **every file with the same name and any extension** is deleted: a recording
  `Film.ts` goes together with `Film.ts.meta`, `Film.ts.cuts`, `Film.eit` and so on, and `Song.mp3` takes `Song.jpg`
  with it. Look at the files in the folder before you delete if other files carry the same name.

Folders cannot be deleted from MediaCockpit.

## Leaving

**RED** (or **POWER**) closes MediaCockpit, starts the channel you were watching again and remembers where you were. **EXIT** does
not: it goes up one folder, and in the list of favorites it only shows a message that **RED** leaves. That way an
**EXIT** that you press without thinking does not throw you out of the plugin.
