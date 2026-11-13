# Settings

Open the settings with **MENU** and then *Setup*. The screen is the standard Enigma2 setup screen. Lines marked
*intermediate* or *expert* are shown only when the setup level of the box is at least that high.

## Browsing

| Setting | Default | Effect |
|---|---|---|
| *Start with top level favorites* | On | On: MediaCockpit starts with the list of your favorites. Off: it starts in the folder you left it in |
| *Sort* | Alpha sort up | The order of the tiles: *Alpha sort up* (A to Z), *Alpha sort down* (Z to A), *Date sort down* (oldest first), *Date sort up* (newest first). Only pictures have a date, see [User Guide](User-Guide#order-of-the-tiles) |
| *Sort across directories* | Off | Sorts by the file name alone instead of the whole path. Only matters for a list that holds files from several folders; in a normal folder you see no difference |
| *Show parent directory tile* | On | Shows the parent tile (`..`) as the first tile of every folder. The **PREVIOUS** key goes up either way |

## Tile look

| Setting | Default | Effect |
|---|---|---|
| *Tile foreground color* | default (light grey) | Text colour of the tiles |
| *Tile background color* | default (dark blue) | Colour of the tiles |
| *Tile selection foreground color* | default (white) | Text colour of the tile with the cursor |
| *Tile selection background color* | default (light blue) | Colour of the tile with the cursor |
| *Tile selection size offset* | 10 | How much larger the tile with the cursor is, in pixels per side (0 to 50) |
| *Tile selection font offset* | 2 | How much larger its text is, in points (0 to 10) |
| *Tile selection frame* | On | Draws a frame around the tile with the cursor |
| *Tile selection frame color* | default (light grey) | Colour of that frame |

The colours can be any colour name of the skin or *default*.

## Pictures and thumbnails

| Setting | Default | Effect |
|---|---|---|
| *Create thumbnails* | On | Makes the thumbnails when a folder is loaded. See [Pictures](Pictures#thumbnails) |

## Slideshow

| Setting | Default | Effect |
|---|---|---|
| *Slideshow duration* | 5 s | How often a new picture appears, 3 to 30 seconds |
| *Slideshow animation* | Cross-dissolve | The transition, see [Slideshows](Slideshows#transitions). Also changed with **BLUE** during the slideshow |
| *Transition duration* | 1.2 s | How long a transition takes: 0.6, 0.9, 1.2, 1.6 or 2.0 seconds. Needs PicAniCockpit |
| *Transition quality* | normal | *low*, *normal* or *high*. Higher looks better and needs more memory and preparation time. Needs PicAniCockpit |
| *Ken Burns effect* | Off | Every picture slowly zooms in while it is shown. Needs PicAniCockpit |
| *Slideshow endless loop* | Off | Off: the slideshow ends after the last picture. On: it starts again |
| *Picture background color* | black | The colour behind a picture that does not fill the screen |

## Videos

| Setting | Default | Level | Effect |
|---|---|---|---|
| *Resume video at last position* | Off | intermediate | Asks whether to continue a video where you stopped it |
| *Video start at* | beginning | intermediate | *beginning*, *first mark* or *event start*, see [Movies](Movies#where-the-video-starts) |
| *Movie date format* | DD.MM.YYYY HH:MM | | How the date is written in the information about a video. Twelve formats to choose from |

## Cache and log

| Setting | Default | Level | Effect |
|---|---|---|---|
| *Cache directory* | `/etc/enigma2` | | Where `mediacockpit.db` lives. Applies after a restart; the new place gets a full first scan. See [Cache and Loading](Cache-and-Loading#where-the-database-is) |
| *Log level* | INFO | expert | *ERROR*, *INFO* or *DEBUG*. See [Troubleshooting](Troubleshooting#the-log) |

## Not in the setup screen

These are remembered by MediaCockpit itself:

- The **favorites**: edit them with the **BLUE** key in the tile screen.
- The **folder you were in** when you left.
- The **transition** that you chose with **BLUE** in the slideshow.
