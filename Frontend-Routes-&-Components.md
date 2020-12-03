# Frontend Routes

* All routes matching ``/``
  * ``Sidebar``
    * ``Search``
    * ``Library``
    * ``Playlists``
  * ``Music Player``

* Exact match ``/``
  * ``AlbumIndex`` – Show all albums sorted by release date

* ``/albums``
  * ``AlbumIndex`` – Show all albums sorted by release date

* ``/albums/:albumId``
  * ``AlbumShow``

* ``/library/``
  * ``AlbumIndex`` – show only albums in which current user has a saved song, sorted by save create_date

* ``/library/playlists/new``
  * ``PlaylistForm``

* ``/library/playlists/:playlistId/edit``
  * ``PlaylistForm``

* ``/library/playlists/:playListId``
  * ``PlaylistShow``









