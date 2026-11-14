# MediaCockpit (MDC)

MediaCockpit is a media browser for Enigma2 set-top boxes (OpenViX and compatible images). It shows the pictures,
videos and music on your disks and network shares as a grid of tiles, plays slideshows with animated transitions,
plays videos and music, and understands playlists (`.m3u`). The files are known to a permanent cache database, so a
folder opens at once, without waiting for a disk to spin up.

![Screenshot](mdc2.jpg)

The screenshots in this wiki show the German user interface. The plugin is translated into German and Italian; texts
without a translation (the newest ones may not have an Italian one yet) and all other languages show the English text.

This wiki describes the current development state, which is newer than the last release (0.19.0). New since then: the
colours of the tiles and of the picture background come from the skin instead of settings; playlists show a line they
cannot use as an unavailable tile and add their files to the cache themselves; more picture formats (`.bmp`, `.gif`)
and music formats are listed; the yellow key can load a folder with its subdirectories; and the date of a video follows
the date style of the box. Also new: the files of a folder can be put in your own order with **PREVIOUS** and **NEXT**,
stored in a hidden file in the folder (*Manual sort*). **EXIT** goes up one folder now, only **RED** and **POWER**
leave the plugin, and *Delete file* is in the **MENU**.

## What it does

- **Tiles.** Folders, playlists, pictures (as thumbnails), videos and songs in one grid, 15 per page in the standard skin.
  See [User Guide](User-Guide).
- **Slideshows.** Of a folder or of a playlist, with 18 transitions, a slow zoom (Ken Burns) and mixed content:
  videos play with their sound inside the slideshow. See [Slideshows](Slideshows).
- **Background music.** The songs of the same folder or playlist play while the pictures run. The music pauses for a
  video and goes on in the same song afterwards. See [Music Player](Music-Player).
- **Music player.** Cover, tags, queue, shuffle and repeat. See [Music Player](Music-Player).
- **Playlists.** Plain `.m3u` files with entries from anywhere on your disks. See [Playlists](Playlists).
- **Videos.** Played by the same player as in MovieCockpit, with resume and smart skipping. See [Movies](Movies).
- **Pictures.** Thumbnails, automatic rotation by the EXIF data, manual rotation and an information screen with the
  camera data. See [Pictures](Pictures).
- **Instant folders.** Everything comes from the cache. See [Cache and Loading](Cache-and-Loading).

## Quick start

1. Start **MediaCockpit** from the plugin menu or the extensions menu.
2. Open a folder with **OK**. Press **PLAY** on a picture to start a slideshow from there.
3. If a folder is missing files that you added later, put the cursor on one of its files (or on the parent tile) and
   press **YELLOW** to load the folder into the cache (see [Cache and Loading](Cache-and-Loading)).

## Pages

| Page | Content |
|---|---|
| [Installation](Installation) | Requirements, installing, first start, removal |
| [User Guide](User-Guide) | The tile screen: tiles, navigation, favorites, sorting, deleting |
| [Keys and Buttons](Keys-and-Buttons) | Every key on every screen |
| [Slideshows](Slideshows) | Starting a slideshow, transitions, rotating, videos and music inside |
| [Playlists](Playlists) | The `.m3u` format, how playlists behave, examples |
| [Music Player](Music-Player) | The music player and the background music |
| [Movies](Movies) | Playing videos, resume, smart skipping, thumbnails |
| [Pictures](Pictures) | Thumbnails, rotation, the information screen |
| [Supported Files](Supported-Files) | Which file types are listed and played |
| [Cache and Loading](Cache-and-Loading) | How MediaCockpit knows your files and how to bring it up to date |
| [Settings](Settings) | Every setting, its default and its effect |
| [Troubleshooting](Troubleshooting) | Common problems and the log |

## Related plugins

MediaCockpit is the visible part of a small family. The others are installed with it as dependencies:

| Plugin | Role |
|---|---|
| CacheCockpit (CAC) | The SQL cache and the file manager behind the tiles |
| MountCockpit (MNC) | Favorites (bookmarks), mount points, network shares |
| PicAniCockpit | The slideshow transitions and the Ken Burns zoom |
| ComponentsCockpit (COC) | Skin converters, renderers and sources (progress bars and times) |
| FontsCockpit | The fonts used by the skin |

## Licence

GNU General Public License v3.0 or later. Copyright 2018-2026 by xcentaurix.
