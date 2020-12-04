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

## ``songs``

* ``GET`` ``/api/songs`` – retrieves relevant song data
* ``GET`` ``/api/songs/:id`` – retrieve single song data 

## ``playlists``

* ``POST`` ``/api/playlists`` – creates a playlist
* ``GET`` ``/api/playlists`` – retrieves current user's playlist ids and titles
* ``GET`` ``/api/playlists/:id`` – retrieves all songs in the playlists via association (playlist_songs)
* ``PATCH`` ``/api/playlists/:id`` – add/remove song from playlist, change playlist title
* ``DELETE`` ``/api/playlists/:id`` – delete playlist

## ``playlist_songs``

* ``POST`` ``/api/playlist_songs`` – add song to playlist
* ``DELETE`` ``/api/playlist_songs/:id`` – remove song from playlist

## ``user_saves``

* ``POST`` ``/api/user_saves`` – save a song
* ``DELETE`` ``/api/user_saves/:id`` – unsave a song






