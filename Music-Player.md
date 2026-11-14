# Music Player

MediaCockpit plays the songs (`.mp3`, `.flac`, `.ogg`, `.m4a` and the other formats on
[Supported Files](Supported-Files)) of a folder or a playlist in two ways: in its own **music player** screen, and as
**background music** while a slideshow runs.

## The music player

### Starting it

| You do | Result |
|---|---|
| **OK** on a song tile | The music player opens and plays that song; the other songs of the folder or playlist are its queue |
| **PLAY** on a list that has songs but no pictures and no videos | The music player opens, at the selected song or at the first one |

**PLAY** in a list that also has pictures or videos starts a slideshow with the songs as background music instead.

### The screen

The player uses the same window as the rest of MediaCockpit.

- **Left:** the cover. It is the picture inside the song file, or else a picture called `folder.png`, `folder.jpg`,
  `cover.png`, `cover.jpg` or `coverArt.jpg` (also with a capital first letter) in the folder of the song. Without
  one, a music icon is shown.
- **Right, top:** the title, the artist, the album, and a line with the genre, the year and the track number. They come
  from the tags of the file; a song without tags shows its file name.
- **Below:** the play state (*Playing*, *Paused*, *Stopped*), the shuffle and repeat settings, a progress bar with the
  time played on the left and the time left on the right, and the title of the song that comes next.
- **The queue:** all songs in the order in which they are played, with the current one selected. It scrolls with the
  playback.
- **Header:** the title *MediaCockpit* and a line like `Music player: 2/3 - /media/hdd/audio` with the position in
  the queue and the folder of the song.

### Keys

| Key | Action |
|---|---|
| **OK** | Play the song under the cursor of the queue |
| **PLAY** | Pause / continue |
| **RIGHT** or **NEXT** | Next song |
| **LEFT** or **PREVIOUS** | Previous song |
| **UP** / **DOWN** | Move through the queue |
| **CHANNEL+** / **CHANNEL-** | Skip 30 seconds forward / backward |
| **GREEN** | Shuffle on / off |
| **YELLOW** | Repeat: all, one song, off |
| **STOP**, **EXIT**, **RED** | Stop and leave |

### Shuffle and repeat

**Shuffle** mixes the queue. The song that plays stays first and the others follow in random order; each song is played
once before any is repeated. Switching shuffle off brings the original order back, with the current song still the
current one.

**Repeat** has three modes, and **YELLOW** changes them one after the other:

| Mode | What happens at the end of a song |
|---|---|
| *all* (the default) | The next song plays; after the last one the first one starts again |
| *song* | The same song plays again |
| *off* | After the last song the playback stops (*Stopped*); **PLAY** starts it again |

The **RIGHT** and **LEFT** keys always go to the next and the previous song, round and round, in every mode.

### Leaving

**EXIT** stops the music and goes back to the tile screen with the cursor on the song that played last. While the
music player is open the TV channel is not played; the player uses the same playback as a video.

If a song cannot be played, MediaCockpit tries it once more and then goes on with the next one. If none of the songs
can be played the playback stops with the message *Cannot play*.

## Background music in a slideshow

When a slideshow is started in a list that also contains songs, the songs play in the background:

- They play in **random order**, round and round, until you leave the slideshow.
- A **video** has its own sound. When a video starts, the music is paused; when the video is over, the music goes on
  **in the same song at the same place**.
- The music is not paused when you pause the slideshow with **PLAY**, and it keeps playing after the last picture of
  a slideshow without endless loop, until you press **EXIT**.
- The background music has no screen of its own and no keys; to listen to a list properly use the music player.

For that to work the songs must be in the same list as the pictures: in the same folder, or in the same
[playlist](Playlists). A folder with pictures and songs does that by itself. If you want music from another folder,
use a playlist.
