# Postgres Database Schema

## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on **email**, unique: true
* index on **session_token**, unique: true

## UserSettings

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id         | integer   | not null, indexed, foreign_key         |
| shuffle         | boolean   | not null                  |
| repeat          | boolean   | not null                  |
| volume          | integer   | not null                  |

* **user_id** references **users**
* index on **user_id**

## UserSaves

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id         | integer   | not null, indexed         |
| shuffle         | boolean   | not null                  |
| repeat          | boolean   | not null                  |
| volume          | integer   | not null                  |

* **user_id** references **users**
* index on **user_id**


https://www.tablesgenerator.com/markdown_tables