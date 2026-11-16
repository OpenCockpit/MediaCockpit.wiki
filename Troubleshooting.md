# Troubleshooting

## Files are missing

**A folder does not show the files I added.**
MediaCockpit shows what is in its cache and does not look at the disk when a folder opens. Load the folder: put the
cursor on one of its files (or on the parent tile) and press **YELLOW**. A new folder inside another one shows up
after you reload the folder that holds it. See [Cache and Loading](Cache-and-Loading).

**A playlist shows tiles marked "unavailable".**
Those lines do not point to a usable file: the file does not exist (check the path and the letter case), the line is a
stream address, or the path is a folder. See [Playlists](Playlists#unavailable-entries).

**A playlist shows fewer tiles than it has lines.**
A file that is listed twice gives one tile. And a playlist adds at most 50 files that are not in the cache yet each
time it is opened; a message says how many are left. Open the playlist again, or load the folders with **YELLOW**. See
[Playlists](Playlists#files-that-are-not-in-the-cache-yet).

**A file is not shown although it is loaded.**
Check the extension; see [Supported Files](Supported-Files). A file with another extension, for example `.webp`, is
never listed. Names that start with a dot are hidden.

**Files of a type that was added in an update are not shown.**
They are not in the cache yet. Load the folders again with **YELLOW** (this directory and all its subdirectories), or
reload the favorite: put the cursor on it in the list of favorites and press **YELLOW**.

**A whole disk is gone.**
A favorite on a disk or share that is not mounted is hidden. Mount it, and it is back without a new scan.

**The first start takes a long time.**
The cache is built by a scan of all favorites. Key **8** shows the progress. See
[Cache and Loading](Cache-and-Loading#the-first-scan).

## Pictures

**A picture tile shows an icon, not a thumbnail.**
The thumbnail is made while a folder is loaded, and only if *Create thumbnails* is on. Switch it on and load the folder
again. A picture that cannot be read (damaged file) never gets one.

**A picture is shown turned.**
Rotate it with **YELLOW** in the picture viewer (90 degrees each press). For JPEG files this changes the EXIF
orientation of the file, so it stays that way. A picture that is only slightly crooked can be turned by any angle with
**GREEN**, see [Pictures](Pictures#editing-pictures). Mirrored pictures are not handled.

**GREEN or BLUE in the viewer says "This kind of picture cannot be edited".**
Rotating by any angle and cropping work on `.jpg` and `.png` only. Use **YELLOW** for a 90 degree turn of other types.

**A picture I edited has a twin `name.jpg.orig`, or I deleted a picture and it is still on the disk as `name.jpg.del`.**
That is intended: the first edit keeps the original as `.orig`, and a deleted picture or folder is renamed to `.del`, not
erased. Delete them by hand when you do not need them any more, or rename them back to restore. They are not shown in
MediaCockpit (see [the blacklist](Cache-and-Loading#the-blacklist)).

**Strange files `name.transformed.jpg` (or an old `name.thumbnail.jpg`) appear next to my pictures.**
MediaCockpit made them (the thumbnails of pictures are in the cache now; an old thumbnail file is taken into it and removed
when its folder is loaded); see [Pictures](Pictures#files-next-to-your-pictures).

## Moving files

**PREVIOUS / NEXT do nothing.**
Only pictures, videos and songs of a folder can be moved. On a folder, the parent tile, a playlist or an unavailable
tile nothing happens (in a playlist a message says that its entries cannot be moved). At the first or the last file a
message says so.

**The message "The order cannot be stored" appears.**
MediaCockpit cannot write `.mediacockpit_order` into the folder: the disk is read-only, full, or a network share
without write permission. The order stays as it was. Make the folder writable.

**A file I renamed jumped to the end.**
The order is stored by file name. A file that you rename outside MediaCockpit loses its place, and so does a file that
you move into another folder. Move it back into place with **PREVIOUS** / **NEXT**.

**The order differs from what I put in the file by hand.**
MediaCockpit reads the order file when a folder is loaded into the cache. Load the folder with **YELLOW**. Files that are
not in the file are added at its end when you open the folder in *Manual sort*. Lines that
name files that do not exist are ignored, and a name that appears twice counts once.

## Slideshows

**There are no transitions, the pictures just change.**
PicAniCockpit is missing or could not start. The *Slideshow animation* setting then offers only *none*. Install
`enigma2-plugin-systemplugins-picanicockpit` and restart Enigma2. In the log (level INFO or DEBUG) a line
`PicAniCockpit: available` or `PicAniCockpit: not available` appears when a slideshow starts.

**The slideshow stops after the last picture.**
That is the default. Turn on *Slideshow endless loop*.

**The box runs out of memory in a long slideshow with large pictures.**
Set *Transition quality* to *low*, and try a shorter or no transition.

**A video in the slideshow does not start.**
MediaCockpit tries once more after about eight seconds and then goes on with the next slide. The box may lack the codec
of the file. See the [log](#the-log).

**The slideshow has no sound from the songs.**
Songs only play in the background when they are in the same folder or playlist as the pictures, and they must be of a
[supported type](Supported-Files). See [Music Player](Music-Player#background-music-in-a-slideshow).

## Music

**Nothing happens when I press OK on a song.**
That works in the current version and opens the [music player](Music-Player). In an older version songs could only
play as background music of a slideshow.

**A song is skipped.**
A song that cannot be played is tried once more and then skipped. If none can be played, the player says
*Cannot play*. The format may not be supported by the box.

## Settings

**Some lines are missing in the setup screen.**
Lines marked *intermediate* or *expert* are hidden at a lower setup level of the box. See [Settings](Settings).

## Leaving

**EXIT does not leave MediaCockpit.**
That is intended: **EXIT** goes up one folder. It leaves only in the list of favorites, where there is no folder
above. **RED** (or **POWER**) leaves from anywhere. See [User Guide](User-Guide#leaving).

**There is no key to delete a file or folder.**
Deleting is in the context menu: **MENU**, *Delete*. See [User Guide](User-Guide#deleting-files-and-folders). A picture
can also be deleted with **RED** in the viewer, when the slideshow is paused.

**The cache is still loading although I left MediaCockpit.**
That is intended: a load runs as a job of its own, in the background, and is shown in the job list. See
[Cache and Loading](Cache-and-Loading#loading-in-the-background).

## The log

If something does not work and the lines above do not help, make a log:

1. Open the setup and set *Log level* to *DEBUG* (it is shown at the expert setup level).
2. Repeat what went wrong.
3. Look at the Enigma2 debug log (on OpenViX in `/home/root/logs`). The lines of MediaCockpit start with `MDC:`,
   those of the cache with `CAC:`, those of the transitions with `[PicAniCockpit]`.
4. Set the log level back to *INFO*: *DEBUG* writes a lot.

## Known limits

- A deleted folder is renamed to `name.del`, not erased; a deleted picture in the viewer to `name.jpg.del`.
- Rotating by any angle and cropping work on `.jpg` and `.png` only.
- Only the file types on [Supported Files](Supported-Files) are listed.
- New files are not noticed until the folder is loaded.
