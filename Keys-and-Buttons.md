# Keys and Buttons

Inside every screen of MediaCockpit the help screen of Enigma2 (**HELP**) shows the current keys. This page is the
same information in one place, screen by screen.

## Tile screen

| Key | Action |
|---|---|
| **UP**, **DOWN**, **LEFT**, **RIGHT** | Move the cursor (hold to repeat) |
| **CHANNEL+** / **CHANNEL-** | Previous page / next page |
| **0** | Back to the first tile |
| **OK** | Open the folder or playlist, show the picture, play the video or song (on an unavailable playlist entry: a message) |
| **PLAY** | Start a slideshow (on a folder: of everything in it and below it) or the music player, see [User Guide](User-Guide#the-tiles) |
| **TEXT** | Up one folder |
| **PREVIOUS** (left of **PLAY**) / **NEXT** (right of **PLAY**) | Move the selected file one place backward / forward in its folder, see [User Guide](User-Guide#moving-files) |
| **INFO** | Information about the selected entry |
| **MENU** | The context menu: load cache directory, load progress, delete (file or folder), add to / remove from a playlist, setup, about |
| **RED**, **POWER** | Leave MediaCockpit |
| **GREEN** | Home: the list of your favorites |
| **YELLOW** | Load a folder into the cache; asks whether to include its subdirectories |
| **BLUE** | Edit the favorites (bookmarks): any folder can be one, see [User Guide](User-Guide#favorites-bookmarks-and-home) |
| **8** | Show the load progress |
| **EXIT** | Up one folder, like **TEXT**. In the list of favorites it leaves MediaCockpit, like **RED** |

## Slideshow and picture viewer

The same screen shows a running slideshow and a single picture that you opened with **OK**.

| Key | Action |
|---|---|
| **OK** | Paused or a single picture: show or hide the window with the header and the keys (the picture is smaller while it is shown). Running: show the number and name of the picture for a few seconds |
| **PLAY** | Start or pause the slideshow |
| **STOP** | Stop a playing video and go on with the next slide; otherwise pause the slideshow |
| **RIGHT** or **NEXT** | Next picture |
| **LEFT** or **PREVIOUS** | Previous picture |
| **RED** | Delete the picture. Only for a single picture or a paused slideshow. It asks first; the picture is renamed to `name.jpg.del` |
| **GREEN** | Rotate the picture by any angle, see [Rotate screen](#rotate-screen). Only for a single picture or a paused slideshow, and only for a `.jpg` or `.png` |
| **YELLOW** | Rotate the picture by 90 degrees clockwise |
| **BLUE** | Crop the picture, see [Crop screen](#crop-screen). Only for a single picture or a paused slideshow, and only for a `.jpg` or `.png` |
| **MENU** | Next transition (the name is shown briefly) |
| **INFO** | Information about the picture (only while the slideshow is paused) |
| **EXIT** | Leave the slideshow |

On a picture of another type (BMP, GIF) **GREEN** and **BLUE** show the message *This kind of picture cannot be edited*.
Details are on [Slideshows](Slideshows) and [Pictures](Pictures#editing-pictures).

## Rotate screen

Opened with **GREEN** in the picture viewer. The picture is shown as it will look; the header shows the angle and whether
the corners are cut.

| Key | Action |
|---|---|
| **CHANNEL+** / **CHANNEL-** | Turn clockwise / counterclockwise by 2 degrees per press, up to 45 degrees each way. Hold the key to repeat |
| **BLUE** (*Cut corners*) | Cut away the empty corners (on by default) or keep them as black wedges |
| **YELLOW** (*Reset*) | Back to 0 degrees |
| **GREEN** (*Save*) | Write the rotated picture |
| **RED**, **EXIT** | Cancel, the picture is not changed |

## Crop screen

Opened with **BLUE** in the picture viewer. A frame shows what stays.

| Key | Action |
|---|---|
| **CHANNEL+** / **CHANNEL-** | Bigger / smaller frame, by 5 percent per press (always with the proportions of the picture) |
| **UP**, **DOWN**, **LEFT**, **RIGHT** | Move the frame |
| **OK** or **GREEN** (*Crop*) | Cut the picture to the frame and save it |
| **YELLOW** (*Reset*) | The frame as big as the picture again |
| **RED**, **EXIT** | Cancel, the picture is not changed |

## Information screen

Opened with **INFO** from the tile screen or from a paused slideshow.

| Key | Action |
|---|---|
| **RIGHT** / **LEFT** | Next / previous entry |
| **BLUE** | For a video: make a thumbnail from the video (see [Movies](Movies#thumbnails)) |
| **OK**, **EXIT**, **RED**, **GREEN** | Close |

## Music player

| Key | Action |
|---|---|
| **OK** | Play the song under the cursor of the queue |
| **PLAY** | Pause / continue |
| **RIGHT** or **NEXT** | Next song |
| **LEFT** or **PREVIOUS** | Previous song |
| **UP** / **DOWN** | Move through the queue |
| **CHANNEL+** / **CHANNEL-** | Skip 30 seconds forward / backward in the song |
| **GREEN** | Shuffle on / off |
| **YELLOW** | Repeat: all, one song, off |
| **STOP**, **EXIT**, **RED** | Stop and leave |

Details are on [Music Player](Music-Player).

## Video player

The player is the same as in MovieCockpit.

| Key | Action |
|---|---|
| **PLAY** / **PAUSE**, fast forward, rewind and the other keys of the Enigma2 movie player | As usual |
| **CHANNEL+** / **CHANNEL-** | Skip forward / backward (smart jump, see [Movies](Movies#smart-jump)) |
| **INFO** | Programme information of the video, if it has any |
| **STOP**, **EXIT**, **POWER** | Stop and leave |

## Setup

**MENU**, then *Setup*. This is the standard Enigma2 setup screen and works like the setup screens of the rest of the
box. See [Settings](Settings) for what every line does.
