# Slideshows

## Starting a slideshow

Press **PLAY** on a tile in the tile screen:

| Cursor on | What happens |
|---|---|
| A picture or a video | The slideshow starts at that entry and goes on through the rest of the folder or playlist |
| A folder | A slideshow of **everything in the folder and below it**, starting at the first picture or video. The folder is not opened, and the tile screen is back on that folder when the slideshow ends |
| A playlist | The playlist opens and its slideshow starts at the first picture or video. A folder in the playlist is included with everything in it |
| The parent folder tile or a song | The slideshow starts at the next picture or video |

If the list contains no picture and no video but songs, **PLAY** opens the [music player](Music-Player) instead. A folder
with no picture and no video anywhere below it shows the message *There is no picture or video in the folder.*

The slideshow shows the pictures in the order of the tiles. For a folder that is: the subfolders first, one after the
other and each with its own subfolders first, then the files of the folder itself, everything in the *Sort* order of
the [settings](Settings). Songs found on the way play as background music. For several folders that are not below one
another, put them in a [playlist](Playlists).

Only what is in the [cache](Cache-and-Loading) is shown: load a folder first if it has new files.

## While it runs

The screen shows only the picture, over the whole screen, with a very dark colour of the skin behind pictures that do
not fill it. A new picture appears every *Slideshow duration* (5 seconds by default, 3 to 30); the
transition takes part of that time.

| Key | Action |
|---|---|
| **PLAY** | Pause or start again |
| **RIGHT** / **LEFT** (**NEXT** / **PREVIOUS**) | Next / previous picture at once |
| **STOP** | Pause (or stop a video and go on) |
| **OK** | Show which picture it is (see below). When the slideshow is paused: show or hide the window |
| **MENU** | Next transition |
| **EXIT** | Leave |

Deleting, rotating and cropping work with the slideshow **paused**, see [Editing a picture](#editing-a-picture).

When the last picture has been shown, the slideshow ends with the message *End of slideshow* and stays on the last
picture, unless *Slideshow endless loop* is on: then it starts again at the first one.

![Slideshow with the window shown](mdc3.jpg)

With the slideshow **paused**, **OK** shows the window (screenshot above): the header shows which picture it is
(`3/8 - name`), the footer shows the keys for deleting, rotating, cropping and starting the slideshow, and
the picture becomes a little smaller. **OK** again hides it.

While a slideshow with transitions is **running**, the pictures stay over the whole screen and hide the window. **OK**
then shows the same line, the number and the name of the picture, as a short message with a dark background over the
picture. It goes away after five seconds, or when you press **OK** again. To get at the keys, pause the slideshow
first with **PLAY**.

## Looking at single pictures

**OK** on a picture in the tile screen opens it in the same screen, but without a running slideshow. Step through the
pictures with **LEFT** / **RIGHT**, press **INFO** for the camera data, **PLAY** to start the slideshow from here,
**EXIT** to go back to the tiles. A single picture can be edited the same way as a paused slideshow, see
[Editing a picture](#editing-a-picture).

## Transitions

The transition between two pictures is chosen in the settings (*Slideshow animation*) and can be changed during the
slideshow with the **MENU** key: every press selects the next one and shows its name for a moment. The transitions are
played by PicAniCockpit. The choice is remembered.

| Transition | Looks like |
|---|---|
| Cross-dissolve (the default) | The old picture fades into the new one |
| Fade to black, Fade to white | The old picture fades to a colour, then the new one fades in |
| Push | The new picture pushes the old one out; the direction follows the way you navigate |
| Zoom in | The new picture grows from the centre over the old one |
| Zoom out | The old picture shrinks to the centre and reveals the new one |
| Barn doors, Barn doors vertical | The old picture splits in two halves that slide apart |
| Wipe, Wipe diagonal | The new picture is wiped in with a soft edge |
| Iris | The new picture opens like an iris |
| Blinds, Blinds horizontal | The new picture opens in slats |
| Checkerboard, Dice | The new picture appears in squares |
| Windmill | The new picture appears in turning blades |
| Luma fade | The new picture appears where it is darkest first |
| Light leak | A warm, translucent flash around the cut, like a burnt film |
| random (new effects) | One of the effects above, never the same one twice in a row |
| No transition (cut) | The next picture is simply shown |

*Transition duration* (0.6 to 2.0 seconds, 1.2 by default) sets how long it takes. *Transition quality* (low, normal,
high) trades looks against memory and preparation time: a box that runs out of memory in a long slideshow with large
pictures should use *low*.

### Ken Burns effect

With *Ken Burns effect* on (off by default) every picture slowly zooms in while it is shown, by about ten percent,
and the zoom ends when the next transition begins. It works together with every transition.

Without PicAniCockpit installed there are no transitions and no zoom; the pictures are cut in.

## Editing a picture

With a single picture or a **paused** slideshow (press **PLAY** or **STOP** first) the coloured keys change the picture
that is shown:

| Key | What |
|---|---|
| **RED** | Delete the picture. It asks (*Delete this picture?*, the default is *No*) and renames the picture to `name.jpg.del` |
| **GREEN** | Rotate by any angle, up to 45 degrees each way, optionally cutting away the empty corners |
| **YELLOW** | Rotate by 90 degrees clockwise each time you press it; four presses are back at the start. This one is immediate and works for every picture type |
| **BLUE** | Crop: a frame that you make smaller and move over the picture |

GREEN and BLUE work on `.jpg` and `.png` pictures; for others the message *This kind of picture cannot be edited* is
shown. The keys of the rotate and crop screens are on [Keys and Buttons](Keys-and-Buttons#rotate-screen), and
[Pictures](Pictures#editing-pictures) tells what is written to the disk. After a delete the next picture is shown (when it was the
last one, the viewer closes), and the picture is gone from the tile screen too.

## Videos in a slideshow

A list can contain videos between the pictures. A video is played full screen with its own sound, and the slideshow
goes on with the next entry when it is over. **STOP** ends a video early. If a video does not start, MediaCockpit tries
once more after about eight seconds and then goes on with the next slide. If the end of a video is not reported by the
player, the slideshow goes on five seconds after the length of the video.

Videos that the box cannot play itself, such as **MJPEG** (many cameras and phones record it in `.avi`), Theora, AV1,
ProRes, DV and a few old codecs, are converted on the fly by `ffmpeg` and played from there; `ffmpeg` has to be installed
for that (see [Supported Files](Supported-Files)). The conversion runs while the video plays and needs no space on the
disk, but the video starts a moment later than a normal one.

## Background music

Songs that are in the same list play as background music while the pictures run; see [Music Player](Music-Player).
While a video plays, the music is paused, and it goes on in the same song at the same place afterwards.
