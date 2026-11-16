# Installation

## Requirements

- An Enigma2 box running OpenViX or a compatible image, with Python 3.
- Free space for the cache database (see [Cache and Loading](Cache-and-Loading)); by default it lives in
  `/etc/enigma2`.

## Packages

The package is `enigma2-plugin-extensions-mediacockpit`. It is architecture independent (`all`) and depends on:

| Package | Why |
|---|---|
| `python3-pillow` | Thumbnails, picture rotation and the conversion of BMP and GIF pictures |
| `ffmpeg` | Thumbnails of videos (see [Movies](Movies#thumbnails)) |
| `enigma2-plugin-systemplugins-mountcockpit` | Favorites and mount handling |
| `enigma2-plugin-systemplugins-cachecockpit` | The SQL cache and the file manager |
| `enigma2-plugin-skincomponents-componentscockpit` | Skin converters, renderers and sources |
| `enigma2-plugin-systemplugins-fontscockpit` | The fonts of the skin |
| `enigma2-plugin-systemplugins-picanicockpit` | Slideshow transitions and the Ken Burns zoom |

The package manager installs and removes these automatically; there is nothing to install by hand.

Without PicAniCockpit the plugin still works, but the pictures of a slideshow are simply cut in, one after the other:
there are no transitions and no zoom.

## Installing

Install the package with your usual method (feed, `opkg install`, or the plugin installer). When it finishes it asks
you to **restart Enigma2**. The restart is required.

## First start

1. Start **MediaCockpit** from the plugin menu or from the extensions menu.
2. On the very first start the cache database does not exist yet. MediaCockpit waits until the mounts are known and
   then scans all your favorites (see [Cache and Loading](Cache-and-Loading#the-first-scan)). With a large library
   this takes a while, but it runs in the background: key **8** shows the progress, and you can leave MediaCockpit and
   come back later (see [Cache and Loading](Cache-and-Loading#loading-in-the-background)). Put the *Cache directory* on a
   disk first if the flash memory of the box is small: 20,000 pictures need about 400 MB.
3. Later starts reuse the database and open at once.

The favorites are taken from the folders in `/media` the first time the plugin runs. Any folder can be a favorite:
change them afterwards with the **blue** key (see [User Guide](User-Guide#favorites-bookmarks-and-home)).

## What happens to the TV

MediaCockpit stops the channel you were watching while it is open. When you leave it, the channel is started again.

## Removing

Remove the package with the package manager. Your pictures, videos and music are not touched. The files that
MediaCockpit made next to your pictures, including the order files `.mediacockpit_order` (see
[Pictures](Pictures#files-next-to-your-pictures)), and the cache database (`mediacockpit.db`) stay. Delete them by hand if you want them gone.
