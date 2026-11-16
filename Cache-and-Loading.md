# Cache and Loading

MediaCockpit does not read your disks when it shows a folder. It shows what it finds in its **cache**, a database
file that knows every picture, video, song and playlist in your favorites: names, dates, the camera data of pictures
and your own order of the files. That is why a folder opens at once, even on a disk that has to spin up or on a network share.

The price is that the cache must be told when files change. This page explains when it learns about files by
itself, and what you have to do otherwise.

## The most important rule

**MediaCockpit only shows files that are in the cache.** A file you copied to the disk yesterday is not shown until
its folder has been loaded. A [playlist](Playlists) is the exception: it adds the files it lists to the cache itself.

## The first scan

The cache is a file called `mediacockpit.db`, by default in `/etc/enigma2` (see *Cache directory* in the
[settings](Settings)). When it does not exist, which is the case after installing, MediaCockpit builds it: as soon as
the mounts of the box are known, it walks through **all your favorites and everything below them** and loads every
file it lists.

- A load is a **job**: a separate program reads the folders, at a low priority, so the box stays responsive while it
  works. Pictures take longer than other files because the thumbnails and rotated copies are made now. A large library
  takes minutes.
- Key **8** (or **MENU** and *Show load progress*) shows the progress. You can close the screen, or leave MediaCockpit:
  the load goes on, see [Loading in the background](#loading-in-the-background).
- It is done once. The next start finds the database and starts at once.

## Loading in the background

A load never runs inside the plugin. It is a job of its own: a separate program, started at a low priority for the
processor and the disk, which the plugin only watches. So:

- **You can leave MediaCockpit while a load runs** (**RED**, **POWER**, or **EXIT** in the list of favorites): the load
  goes on without it. Watch TV, play a recording or use another plugin in the meantime; the box stays responsive.
- **You can see it in the job list** of the box as *Loading: /path* (in your language) with the percentage, whether
  MediaCockpit is open or not.
- **Switching the box off waits** until the load is done, so that the cache is not left half finished.
- **When you open MediaCockpit again**, key **8** shows the progress of the load that is still running.
  The folders are listed again when it is done.
- A request that comes while a load runs (another folder, or **YELLOW** again) waits behind it and starts when it is done.
- What does **not** survive is a restart of Enigma2 or a power cut: a load that is not finished is lost. What it had read
  stays in the cache; load the folder again for the rest (it only reads what is missing or has changed, see below).

This is the reason why the first scan of a large library is not a problem: start it, leave the plugin and come back later.

## Later starts: no scan

When the database exists, MediaCockpit does **not** scan at start-up. It shows the cache as it was. Files that you
added, renamed or removed outside MediaCockpit, for example by copying over the network, are not noticed.

## Bringing the cache up to date

| Do | Effect |
|---|---|
| **YELLOW**, or **MENU** and *Load cache directory* | Reloads **one folder**: it is compared with the cache, and what is new or changed is read, see [A reload reads only what changed](#a-reload-reads-only-what-changed). It shows which folder it is and asks what to load: *This directory only* (the first choice), *This directory and all its subdirectories*, or *Cancel* |
| Open a [playlist](Playlists) | The files of the playlist that are not in the cache yet are added, up to 50 at a time |
| Delete a file or folder (**MENU**, *Delete*) | The cache forgets the file, or the folder and everything in it |
| Move a file with **PREVIOUS** / **NEXT** | The new order is written to `.mediacockpit_order` in the folder and stored in the cache at once, without reading the folder again |
| Rotate, crop or delete a picture in the viewer | The cache entry and the thumbnail are renewed, or the entry is removed |

### A reload reads only what changed

Every entry of the cache stores the **size and the date** of its file. When you load a folder again, MediaCockpit lists
the folder and compares:

- A file whose size and date are the same as in the cache is **not read again**: no camera data is read, no thumbnail
  is made, nothing is written. This is what makes a reload fast. A reload of 20,000 pictures that have not changed takes
  about 20 seconds, where reading them all takes many minutes.
- A **new** file is read and gets its thumbnail.
- A **changed** file (another size or date) is read again: camera data, thumbnail and rotated copy are made new.
- A file that is **gone** from the disk is removed from the cache. This happens at the end of a load that was finished;
  a load that you cancelled removes nothing.
- The lists stay filled while a reload runs. They are not emptied first, and a load that is cancelled or stopped
  loses nothing.

A cache from an older version has no sizes and dates yet, so the first reload after an update reads everything once.

A load also reads the order file `.mediacockpit_order` of every folder it loads (see
[User Guide](User-Guide#moving-files)) and stores the place of each file in the cache. If you edit the order file
outside MediaCockpit, load the folder to make the change visible. A cache that was made by an older version gets the
new column by itself; the places show up as the folders are loaded again.

While a load runs, a progress screen shows the file that is being read. Folders you load are listed again when it is
done. If you ask for another load while one runs, it waits and starts when the first one is done. *Cancel* on the
progress screen stops the load that runs and drops the ones that wait; what was read until then stays in the cache.
A load that is not finished when Enigma2 restarts or the box is switched off is lost: load the folder again. The job
is shown in the job list as *Loading: /path*.

Which folder **YELLOW** reloads depends on the tile under the cursor: on a **file** or on the **parent tile** (`..`) it
is the folder you are in, on a **folder** tile it is that folder.

A typical case: you copied a folder of new holiday pictures, with sub-folders, onto the disk. The new folder is not
shown in its parent folder yet. Open the parent folder, put the cursor on the parent tile (`..`) and press **YELLOW**:
choose *This directory only* to make the new folder appear. Select the new folder, press **YELLOW** again and choose
*This directory and all its subdirectories* to load all its pictures and make their thumbnails in one go. A choice of
*This directory only* would load only the files directly in it.

### Links to folders

A symbolic link to a folder is shown as a folder tile and can be opened like one. When a load reads the folders below a
favorite, it does not follow a link to a folder that it has read already, or to a folder above it: a link that points
back up the tree does not make the load run in circles.

### The blacklist

Some files and folders must not be loaded: the backup `name.jpg.orig` of an edited picture, a folder that was deleted
(`name.del`), the thumbnail folder of a NAS. They are named in the **blacklist**, a text file
`/etc/enigma2/mediacockpit_blacklist.conf`:

```
# MediaCockpit: the files and folders that the cache does not load ...
*.del
*.org
*.orig
.@__thumb
```

- One **pattern** per line. It is matched against the **name** of every file and folder (not the whole path), with `*`
  for any text, `?` for one character and `[abc]` for one of those characters. Upper and lower case matter.
- A folder that matches is skipped with **everything in it**.
- Empty lines, and lines that start with `#`, are ignored.
- The file is made with the four patterns above when it is missing, so you can edit it at once. It is read again at the
  start of every load. After a change, load the folder (**YELLOW**) to apply it.
- Do not remove `*.del`: it keeps the folders that you deleted in MediaCockpit out of the lists.

A file that is on the blacklist is not shown, but it stays on the disk and in the folder. Files that the blacklist
hides are also removed from the cache the next time the folder is loaded to the end.

## Favorites

Only what is below a **favorite** is known to the cache. A favorite is any folder you choose, see
[User Guide](User-Guide#favorites-bookmarks-and-home). A new favorite (the **BLUE** key, see
[User Guide](User-Guide#favorites-bookmarks-and-home)) is empty until it has been loaded: select it in the list of
favorites (**GREEN**), put the cursor on it and press **YELLOW**: choose *This directory and all its subdirectories*. That
is the same as the first scan for that favorite. To reload a favorite from deep inside it, go up to its folder first.

A favorite on a disk or a network share that is **not mounted** is hidden. Its entries stay in the cache and come
back when the share is mounted again, without a new scan.

## Where the database is

The cache is one file, `mediacockpit.db`, in the folder set as *Cache directory* (`/etc/enigma2` by default, which is
on the flash memory of many boxes). It holds one row for every file, about 1 KB each, most of it the camera data of
pictures, and a thumbnail of every picture, about **20 KB** each. The thumbnails are by far the biggest part. A real
example: 23,025 entries, 22,176 of them pictures, make a database of about **526 MB**, 438 MB of that thumbnails. So
20,000 pictures need roughly **400 MB or more**, which does not fit on the flash memory of most boxes: set *Cache
directory* to a folder on a **disk** (for example `/media/hdd`) before the first scan. The size does not slow
anything down: one file is enough for a library of that size, and a folder is found through an index, so opening a
folder does not get slower with the number of pictures. The change of *Cache directory* applies after the next restart of
Enigma2, and the new place starts with a full first scan.

To rebuild the cache from nothing, leave MediaCockpit, delete `mediacockpit.db` and restart Enigma2: the first scan
runs again. Your pictures, videos and music are not touched.
