Database Schema
======

## users

| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| id              |  integer  | not null, primary key     |
| email           |   string  | not null, indexed, unique |
| name            | string    | not null                  |
| password_digest |   string  | not null                  |
| session_token   |   string  | not null, indexed, unique |
| created_at      |  datetime | not null                  |
| updated_at      |  datetime | not null                  |

## events

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| title        |   string  | not null                       |
| location     |   string  | not null                       |
| starts       |  datetime | not null                       |
| ends         |  datetime | not null                       |
| description  |    text   | not null                       |
| organizer_id |  integer  | not null, indexed, foreign key |
| category     |   string  | not null                       |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

## tickets

|  column name | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| event_id     |  integer  | not null, indexed, foreign key |
| user_id      |  integer  | not null, indexed, foreign key |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

## bookmarks

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| user_id     |  integer  | not null, indexed, foreign key |
| event_id    |  integer  | not null, indexed, foreign key |
| created_at  |  datetime | not null                       |
| updated_at  |  datetime | not null                       |