# Pictures

## Thumbnails

Every picture tile shows a thumbnail. MediaCockpit creates it when a folder is loaded into the cache (see
[Cache and Loading](Cache-and-Loading)) and keeps it in the cache database, not as a file next to the picture. It is
as big as a tile, about 300 by 250 pixels. A picture without a thumbnail shows a picture icon instead. A thumbnail file
`name.thumbnail.jpg` that an older version left next to a picture is taken into the database when the folder is
loaded, and the file is removed.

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

## Files next to your pictures

MediaCockpit adds these files to the folders it loads:

| File | What | Safe to delete? |
|---|---|---|
| `name.transformed.jpg` | The rotated copy | Yes, it is made again if the EXIF data asks for it. A rotation you made by hand with **YELLOW** on a PNG is lost |
| `.mediacockpit_order` (one for the folder) | Your own order of the files, made when you move a file, see [User Guide](User-Guide#moving-files) | Yes, but the order is lost: the folder is sorted by the *Sort* setting again once it is loaded into the cache again |

MediaCockpit does not list them. Other programs on the box or on the network share see them. Deleting a picture in
MediaCockpit (**MENU**, *Delete file*) removes its thumbnail from the cache and deletes its rotated copy too.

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
