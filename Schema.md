# Postgres Database Schema

## ``users``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``email``           | string    | not null, indexed, unique |
| ``name``            | string    | not null                  |
| ``password_digest`` | string    | not null                  |
| ``session_token``   | string    | not null, indexed, unique |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* index on ``email, unique: true``
* index on ``session_token, unique: true``

## ``artists``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``name``            | string    | not null, indexed, unique |
| ``bio``             | text      |                           |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* index on ``name, unique: true``

## ``albums``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``artist_id``       | integer   | not null, indexed, foreign key  |
| ``title``           | string    | not null, indexed         |
| ``genre``           | string    | not null                  |
| ``release_date``    | date      | not null                  |
| ``description``     | text      |                           |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* ``artist_id`` references ``artists``
* index on ``[:artist_id, :title], unique: true``

## ``songs``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``album_id``        | integer   | not null, indexed, foreign key  |
| ``title``           | string    | not null, indexed         |
| ``track_number``    | string    | not null                  |
| ``play_count``      | integer   | not null                  |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* ``album_id`` references ``album``
* index on ``:album_id``
* index on ``:title``

## ``playlists``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``user_id``         | integer   | not null, indexed, foreign key         |
| ``title``           | string    | not null, indexed         |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* ``user_id`` references ``users``
* index on ``:user_id``
* index on ``:title``

## ``playlist_songs``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``playlist_id``     | integer   | not null, indexed, foreign key         |
| ``song_id``         | integer   | not null, indexed, foreign key         |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* ``playlist_id`` references ``playlists``
* ``song_id`` references ``songs``

## ``user_saves``

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``user_id``         | integer   | not null, indexed, foreign key         |
| ``song_id``         | integer   | not null, indexed, foreign key         |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* ``user_id`` references ``users``
* ``song_id`` references ``songs``
* index on ``[:user_id, :song_id], unique: true``

## ``user_settings`` (Bonus)

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| ``id``              | integer   | not null, primary key     |
| ``user_id``         | integer   | not null, indexed, foreign_key         |
| ``shuffle``         | boolean   | not null                  |
| ``repeat``          | boolean   | not null                  |
| ``volume``          | integer   | not null                  |
| ``created_at``      | datetime  | not null                  |
| ``updated_at``      | datetime  | not null                  |

* ``user_id`` references ``users``
* index on ``user_id``
* _defaults: ``false, false, 100``_