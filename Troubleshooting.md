# Troubleshooting

## Files are missing

**A folder does not show the files I added.**
MediaCockpit shows what is in its cache and does not look at the disk when a folder opens. Load the folder: put the
cursor on one of its files (or on the parent tile) and press **YELLOW**. A new folder inside another one shows up
after you reload the folder that holds it. See [Cache and Loading](Cache-and-Loading).

**A playlist shows fewer entries than it has lines.**
Entries are dropped silently when the file does not exist, is of an unsupported type, is a stream address, or is
not in the cache. Load the folders the playlist points to. See [Playlists](Playlists#why-an-entry-may-be-missing).

**A file is not shown although it is loaded.**
Check the extension; see [Supported Files](Supported-Files). A `.bmp`, `.gif`, `.ogg` or `.flac` is never listed. Names
that start with a dot are hidden.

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
Rotate it with **YELLOW** in the picture viewer. For JPEG files this changes the EXIF orientation of the file, so it
stays that way. Mirrored pictures are not handled.

**Strange files `name.thumbnail.jpg` and `name.transformed.jpg` appear next to my pictures.**
MediaCockpit made them; see [Pictures](Pictures#files-next-to-your-pictures).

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
Songs only play in the background when they are in the same folder or playlist as the pictures, and only `.mp3` and
`.wma` count. See [Music Player](Music-Player#background-music-in-a-slideshow).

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

## The log

If something does not work and the lines above do not help, make a log:

1. Open the setup and set *Log level* to *DEBUG* (it is shown at the expert setup level).
2. Repeat what went wrong.
3. Look at the Enigma2 debug log (on OpenViX in `/home/root/logs`). The lines of MediaCockpit start with `MDC:`,
   those of the cache with `CAC:`, those of the transitions with `[PicAniCockpit]`.
4. Set the log level back to *INFO*: *DEBUG* writes a lot.

## Known limits

- Playlists cannot be edited in MediaCockpit.
- Folders cannot be deleted in MediaCockpit; files can.
- A slideshow runs through the list that is shown, not through the sub-folders; use a playlist for that.
- Only `.jpg`, `.jpeg` and `.png` pictures and `.mp3` and `.wma` songs are listed.
- New files are not noticed until the folder is loaded.
