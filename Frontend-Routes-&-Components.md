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
  * ``AlbumIndex``

* ``/albums/:albumId``
  * ``AlbumShow``

* ``/library/recently-added``
  * ``AlbumIndex`` – show only albums in which current user has a saved song, sorted by save create_date

* ``/library/artists``
  * ``ArtistIndex`` – show only artists in which current user has a saved song

* ``/library/albums``
  * ``AlbumsIndex`` – show only albums in which current user has a saved song

* ``/library/songs``
  * ``SongsIndex`` – show only songs in which current user has a saved song

* ``/library/playlists/new``
  * ``PlaylistForm``

* ``/library/playlists/:playlistId/edit``
  * ``PlaylistForm``

* ``/library/playlists/:playListId``
  * ``PlaylistShow``









