# Frontend Routes

* All routes matching ``/``
  * ``Nav``
    * ``Search``
    * ``Playlists``
  * ``Main``
    * ``Music Player``
    * ``Content``

* ``/`` redirects to ``/albums``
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









