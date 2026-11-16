# Movies

MediaCockpit lists the videos in your folders next to the pictures and songs, and plays them with the same player
as MovieCockpit.

## Playing a video

**OK** on a video tile opens the player. **STOP**, **EXIT** or **POWER** stop the video and go back to the tile
screen. The player shows the usual Enigma2 info bar, and the usual keys of the Enigma2 movie player work: pause,
fast forward, rewind and so on.

Which videos the box can play depends on the box and its image, not on MediaCockpit. MediaCockpit lists every file
with a [video extension](Supported-Files) and hands it to Enigma2. If the box lacks the codec, Enigma2 says so, or the
picture stays black.

There is one exception: videos in a codec that the video decoder of the box has no input for (**MJPEG**, which many cameras
and phones write into `.avi` files, and also Theora, AV1, ProRes, DV and a few old ones) are converted to H.264 on the
fly by `ffmpeg`, and the player plays the result. It happens both in the tile screen and in a slideshow, needs no space on
the disk and is not visible, except that the video starts a moment later.

Videos inside a slideshow are played by the slideshow, not by this player; see [Slideshows](Slideshows#videos-in-a-slideshow).

## Where the video starts

Two settings decide where a video starts. They are shown when the setup level of the box is *intermediate* or higher
(see [Settings](Settings)).

| Setting | Effect |
|---|---|
| *Resume video at last position* | Off by default. When on, MediaCockpit asks whether to continue where you stopped the last time |
| *Video start at* | *beginning* (the default), *first mark* (the first mark in the cut list of a recording, with the recording margin taken into account) or *event start* (the real start of the programme, skipping the margin before it) |

*First mark* and *event start* make sense for recordings that were made by the box; other videos have no marks.

## Smart jump

**CHANNEL+** and **CHANNEL-** skip forward and backward. The step is not fixed: it gets shorter as you home in, for
example on the end of a commercial break.

| Press | Step |
|---|---|
| The first jump | 5 minutes |
| Every time you **change direction** | The step gets shorter: 1 minute, then 30 seconds, then 15 seconds |
| No key for 5 seconds | Everything starts again with 5 minutes |

Jumps never go before the start of the file and never closer than 5 seconds to the end. The player is the same as in
MovieCockpit, where the smart jump is described in more detail on its *Playback* page.

## Thumbnails

A video tile shows a film icon. If there is a picture called `name.thumbnail.jpg` next to the video, the tile
shows that instead.

To make one: select the video, press **INFO**, and press **BLUE** (*Thumbnail*) in the information screen. The box
takes a frame half a second into the video, scales it to 320 pixels wide and saves it next to the video as
`name.thumbnail.jpg`. This needs the `ffmpeg` package, which is installed with the plugin. While it works the **BLUE**
key is hidden.

You can also put your own picture there: any JPEG with that name will be used.

## Dates

The date and time in the information about a video are written in the date style and the time style of the box, the
same as in the Enigma2 movie list. MediaCockpit has no setting of its own for them: change them in the user interface
settings of the box.
