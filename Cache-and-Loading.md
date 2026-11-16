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
  the load goes on. It is listed in the job list, and when you switch the box off, it waits until the load is done.
- It is done once. The next start finds the database and starts at once.

## Later starts: no scan

When the database exists, MediaCockpit does **not** scan at start-up. It shows the cache as it was. Files that you
added, renamed or removed outside MediaCockpit, for example by copying over the network, are not noticed.

## Bringing the cache up to date

| Do | Effect |
|---|---|
| **YELLOW**, or **MENU** and *Load cache directory* | Reloads **one folder**: its entries are deleted from the cache and read again. It shows which folder it is and asks what to load: *This directory only* (the first choice), *This directory and all its subdirectories*, or *Cancel* |
| Open a [playlist](Playlists) | The files of the playlist that are not in the cache yet are added, up to 50 at a time |
| Delete a file (**MENU**, *Delete file*) | The cache forgets the file |
| Move a file with **PREVIOUS** / **NEXT** | The new order is written to `.mediacockpit_order` in the folder and stored in the cache at once, without reading the folder again |
| Rotate a picture with **YELLOW** in the slideshow | The cache entry and the thumbnail are renewed |

A load also reads the order file `.mediacockpit_order` of every folder it loads (see
[User Guide](User-Guide#moving-files)) and stores the place of each file in the cache. If you edit the order file
outside MediaCockpit, load the folder to make the change visible. A cache that was made by an older version gets the
new column by itself; the places show up as the folders are loaded again.

While a load runs, a progress screen shows the file that is being read. Folders you load are listed again when it is
done. If you ask for another load while one runs, it waits and starts when the first one is done. *Cancel* on the
progress screen stops the load that runs and drops the ones that wait; what was read until then stays in the cache.
A load that is not finished when Enigma2 restarts or the box is switched off is lost: load the folder again.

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

## Favorites

Only what is below a **favorite** is known to the cache. A new favorite (the **BLUE** key, see
[User Guide](User-Guide#favorites-bookmarks-and-home)) is empty until it has been loaded: select it in the list of
favorites (**GREEN**), put the cursor on it and press **YELLOW**: choose *This directory and all its subdirectories*. That
is the same as the first scan for that favorite. To reload a favorite from deep inside it, go up to its folder first.

A favorite on a disk or a network share that is **not mounted** is hidden. Its entries stay in the cache and come
back when the share is mounted again, without a new scan.

## Where the database is

The cache is one file, `mediacockpit.db`, in the folder set as *Cache directory* (`/etc/enigma2` by default, which is
on the flash memory of many boxes). It holds one row for every file, about 1.3 KB each, most of it the camera data of
pictures, and a small thumbnail of every picture: 20000 pictures need roughly 25 MB for the rows plus a few KB for
each thumbnail. One file is enough for a library of that size: a folder is found
through an index, so opening a folder does not get slower with the number of pictures. If the flash is small, point
*Cache directory* at a disk. The change applies after the next restart of Enigma2, and the new place starts with a full first scan.

To rebuild the cache from nothing, leave MediaCockpit, delete `mediacockpit.db` and restart Enigma2: the first scan
runs again. Your pictures, videos and music are not touched.
