# Cache and Loading

MediaCockpit does not read your disks when it shows a folder. It shows what it finds in its **cache**, a database
file that knows every picture, video, song and playlist in your favorites: names, dates, the camera data of pictures
and the thumbnails. That is why a folder opens at once, even on a disk that has to spin up or on a network share.

The price is that the cache must be told when files change. This page explains when it learns about files by
itself, and what you have to do otherwise.

## The most important rule

**MediaCockpit only shows files that are in the cache.** A file you copied to the disk yesterday is not shown until
its folder has been loaded. The same is true for the entries of a [playlist](Playlists).

## The first scan

The cache is a file called `mediacockpit.db`, by default in `/etc/enigma2` (see *Cache directory* in the
[settings](Settings)). When it does not exist, which is the case after installing, MediaCockpit builds it: as soon as
the mounts of the box are known, it walks through **all your favorites and everything below them** and loads every
file it lists.

- It works one entry at a time, so the box stays responsive. That is at most about a hundred entries per second;
  pictures take longer because the thumbnails and rotated copies are made now. A large library takes minutes.
- Key **8** (or **MENU** and *Show load progress*) shows the progress.
- It is done once. The next start finds the database and starts at once.

## Later starts: no scan

When the database exists, MediaCockpit does **not** scan at start-up. It shows the cache as it was. Files that you
added, renamed or removed outside MediaCockpit, for example by copying over the network, are not noticed.

## Bringing the cache up to date

| Do | Effect |
|---|---|
| **YELLOW** (*Load cache directory*) | Reloads **one folder**: its entries are deleted from the cache and read again. Folders inside it are **not** included. Asks first, and shows which folder it is |
| **MENU**, *Load cache bookmark* | Reloads the **whole favorite** the selected tile belongs to, with everything below it. Asks first. This is the same as the first scan for that favorite |
| Delete a file with **RED** | The cache forgets the file |
| Rotate a picture with **YELLOW** in the slideshow | The cache entry and the thumbnail are renewed |

While a load runs, a progress screen shows the file that is being read. Folders you load are listed again when it is
done.

Which folder **YELLOW** reloads depends on the tile under the cursor: on a **file** or on the **parent tile** (`..`) it
is the folder you are in, on a **folder** tile it is that folder.

A typical case: you copied a folder of new holiday pictures onto the disk. The new folder is not shown in its parent
folder yet. Open the parent folder, put the cursor on the parent tile (`..`) and press **YELLOW** to reload it: the new
folder appears. Select the new folder and press **YELLOW** again to load its pictures and make their thumbnails. If the
new folder has sub-folders, load each of them the same way, or use *Load cache bookmark* once for the whole favorite.

## Favorites

Only what is below a **favorite** is known to the cache. A new favorite (the **BLUE** key, see
[User Guide](User-Guide#favorites-bookmarks-and-home)) is empty until it has been loaded: select it in the list of
favorites (**GREEN**), press **MENU** and choose *Load cache bookmark*.

A favorite on a disk or a network share that is **not mounted** is hidden. Its entries stay in the cache and come
back when the share is mounted again, without a new scan.

## Where the database is

The cache is one file, `mediacockpit.db`, in the folder set as *Cache directory* (`/etc/enigma2` by default, which is
on the flash memory of many boxes). It also holds the thumbnails, so it grows with the number of pictures; for a
library of several thousand pictures plan for tens of megabytes. If the flash is small, point *Cache directory* at a
disk. The change applies after the next restart of Enigma2, and the new place starts with a full first scan.

To rebuild the cache from nothing, leave MediaCockpit, delete `mediacockpit.db` and restart Enigma2: the first scan
runs again. Your pictures, videos and music are not touched.
