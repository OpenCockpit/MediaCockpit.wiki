# Pictures

## Thumbnails

Every picture tile shows a thumbnail. MediaCockpit creates it when a folder is loaded into the cache (see
[Cache and Loading](Cache-and-Loading)) and keeps it in the cache database, not as a file next to the picture. It is
as big as a tile, about 300 by 250 pixels. A picture without a thumbnail shows a picture icon instead. A thumbnail file
`name.thumbnail.jpg` that an older version left next to a picture is taken into the database when the folder is
loaded, and the file is removed. A thumbnail needs about 20 KB in the database, see
[Cache and Loading](Cache-and-Loading#where-the-database-is).

A picture that was **changed** (edited with MediaCockpit or by another program: its size or date is different) gets a
new thumbnail and a new rotated copy the next time its folder is loaded. A picture that has not changed keeps what it has;
it is not read again.

Thumbnails are made only when *Create thumbnails* is on (it is on by default). If you switch it on later, load the
folders again.

## Automatic rotation

Cameras note in the file how the camera was held (the EXIF orientation). MediaCockpit reads it:

- A picture that was taken upright needs nothing.
- A picture that was taken turned (orientation 6, 8 or 3) gets a rotated copy next to it, `name.transformed.jpg`.
  The copy is used for the thumbnail and for showing the picture. The original is not changed.
- Mirrored orientations are not handled.

## Rotating pictures

**YELLOW** in the picture viewer or in the slideshow turns the picture 90 degrees clockwise each time. The picture on
the screen, the thumbnail and the rotated copy are updated.

For **JPEG** files the EXIF orientation of the **original file is rewritten** to match, so other programs and the next
start show the picture the same way; the picture data is not touched. Four presses are back at the start, and the
rotated copy is deleted again. For **PNG** files there is no EXIF data: the rotation only lives in the rotated copy.

Because the file is written, keep a backup of pictures you cannot replace.

## Editing pictures

In the picture viewer, with a single picture or a paused slideshow (see [Slideshows](Slideshows#editing-a-picture)), the
coloured keys edit the picture that is shown. The keys are on [Keys and Buttons](Keys-and-Buttons#rotate-screen).

| Key | What it does |
|---|---|
| **RED** (*Delete*) | Deletes the picture, after a question. It is **renamed** to `name.jpg.del`, not erased: rename it back to get it again. The picture, its thumbnail and its rotated copy leave the lists and the cache at once |
| **GREEN** (*Rotate*) | Rotates by any angle, 2 degrees per press, up to 45 degrees each way. With *Cut corners* on (the default) the empty corners of the turned picture are cut away, so the result is a rectangle again with the proportions of the picture; with it off the corners stay as black wedges. **GREEN** saves |
| **BLUE** (*Crop*) | Shows a frame the size of the picture. Make it smaller (always with the proportions of the picture) and move it with the arrow keys, then **OK** or **GREEN** cuts the picture to the frame |
| **YELLOW** | Turns by 90 degrees, see [Rotating pictures](#rotating-pictures) |

Rotating by any angle and cropping change the picture data, so they work only on **JPEG** and **PNG** files. For other
types the message *This kind of picture cannot be edited* is shown.

- **The original is kept once.** The first edit that changes the picture data copies the file to `name.jpg.orig`. A
  second edit does not replace that copy, so it always holds the picture as it was before MediaCockpit touched it, and
  you can undo all edits by hand by renaming it back.
- **The camera data stays.** The EXIF data of a JPEG is carried over, with the orientation set to upright and the new
  size. A JPEG is saved with quality 95, which loses a little on top of what was lost the first time; a PNG is saved
  without loss.
- **The file is written safely.** The edited picture is written to a temporary file first and replaces the original only
  when it is complete, so a power cut cannot leave half a picture.
- The thumbnail and the rotated copy are made again, and the picture is changed in the lists straight away.

## Files next to your pictures

MediaCockpit adds these files to the folders it loads or edits:

| File | What | Safe to delete? |
|---|---|---|
| `name.transformed.jpg` | The rotated copy | Yes, it is made again if the EXIF data asks for it. A rotation you made by hand with **YELLOW** on a PNG is lost |
| `name.jpg.orig` | The picture as it was before the first edit (rotate by any angle, crop) | Yes, but then you cannot undo the edits |
| `name.jpg.del` | A picture that you deleted in the viewer | Yes, that is the real delete. Until then you can rename it back |
| `name.del` (a folder) | A folder that you deleted in the tile screen, see [User Guide](User-Guide#a-folder) | Yes (it is the real delete), or rename it back |
| `.mediacockpit_order` (one for the folder) | Your own order of the files, made when you move a file, see [User Guide](User-Guide#moving-files) | Yes, but the order is lost: the folder is sorted by the *Sort* setting again once it is loaded into the cache again |

MediaCockpit does not list them: `.orig`, `.del` and the like are on the [blacklist](Cache-and-Loading#the-blacklist), so
they never show up as pictures. Other programs on the box or on the network share see them. Deleting a picture in the tile
screen (**MENU**, *Delete*) deletes the picture for good and removes its thumbnail from the cache and deletes its rotated copy
too; a `.orig` backup stays.

## The information screen

**INFO** on a picture tile (or in a paused slideshow) opens the information about the picture: the folder, the file
name and the date, and below them the camera data that the picture contains:

| Line | Content |
|---|---|
| Model, Producer | Camera and maker |
| Date / Time | When the picture was taken |
| Width / Height | In pixels |
| Orientation | The EXIF orientation |
| Flash, Metering Mode, Exposure Program | Camera settings |
| ISO Speed Rating, Photographic Sensitivity | Sensitivity |
| Software | The program that last saved the file |
| GPS Altitude, GPS Latitude, GPS Longitude | Where, if the camera knew |
| Exif Version | The version of the EXIF standard |

Lines the picture does not contain are left out. **LEFT** / **RIGHT** show the previous and the next entry, **OK**
or **EXIT** close the screen.

## Supported pictures

`.jpg`, `.jpeg`, `.png`, `.bmp` and `.gif`. A BMP or GIF is converted for the screen. It has no EXIF data, so there
is no camera information and no automatic rotation for it; an animated GIF shows its first picture only. See
[Supported Files](Supported-Files).
