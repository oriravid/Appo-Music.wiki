# Frontend Routes

* All routes matching ``/``
  * ``Sidebar``
    * ``Search``
    * ``Playlists``
  * ``Music Player``

* ``/signin``
  * ``SessionForm``

* ``/signup``
  * ``SessionForm``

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









