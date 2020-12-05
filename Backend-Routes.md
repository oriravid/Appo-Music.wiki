# Backend Routes

## HTML

* ``GET`` ``/`` ``StaticPagesController#root``

## ``users``

* ``POST`` ``/api/users`` – sign up

## ``session``

* ``POST`` ``/api/session`` – log in
* ``DELETE`` ``/api/session`` – log out

## ``artists``

* ``GET`` ``/api/artists`` – retrieves relevant artist data
* ``GET`` ``/api/artists/:id`` – retrieve single artist data 

## ``albums``

* ``GET`` ``/api/albums`` – retrieves relevant album data
* ``GET`` ``/api/albums/:id`` – retrieve single album data 

## ``tracks``

* ``GET`` ``/api/tracks`` – retrieves relevant track data
* ``GET`` ``/api/tracks/:id`` – retrieve single track data 

## ``playlists``

* ``POST`` ``/api/playlists`` – creates a playlist
* ``GET`` ``/api/:user_id/playlists`` – retrieves current user's playlists
* ``GET`` ``/api/playlists/:id`` – retrieves all tracks in the playlists via association (playlist_tracks)
* ``PATCH`` ``/api/playlists/:id`` – add/remove track from playlist, change playlist title
* ``DELETE`` ``/api/playlists/:id`` – delete playlist

## ``playlist_tracks``

* ``POST`` ``/api/playlist_tracks`` – add track to playlist
* ``DELETE`` ``/api/playlist_tacks/:id`` – remove track from playlist

## ``user_saves``

* ``POST`` ``/api/user_saves`` – save a track
* ``DELETE`` ``/api/user_saves/:id`` – unsave a track






