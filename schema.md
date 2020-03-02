Database Schema
======

## `users`

| column name     | data type | details                   |
|-----------------|:---------:|---------------------------|
| id              |  integer  | not null, primary key     |
| email           |   string  | not null, indexed, unique |
| fname           |   string  | not null                  |
| lname           |   string  | not null                  |
| password_digest |   string  | not null                  |
| session_token   |   string  | not null, indexed, unique |
| created_at      |  datetime | not null                  |
| updated_at      |  datetime | not null                  |

- index on `email, unique: true`
- index on `session_token, unique: true`

## `events`

| column name  | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| title        |   string  | not null, indexed, unique      |
| location     |   string  | not null                       |
| starts       |  datetime | not null                       |
| ends         |  datetime | not null                       |
| description  |    text   | not null                       |
| organizer_id |  integer  | not null, indexed, foreign key |
| category     |   string  | not null                       |
| ticket_type  |   string  | not null                       |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

- index on `title, unique: true`
- `organizer_id` references `users`
- index on `organizer_id`

## tickets

|  column name | data type | details                        |
|--------------|:---------:|--------------------------------|
| id           |  integer  | not null, primary key          |
| user_id      |  integer  | not null, indexed, foreign key |
| event_id     |  integer  | not null, indexed, foreign key |
| created_at   |  datetime | not null                       |
| updated_at   |  datetime | not null                       |

- `user_id` references `users`
- `event_id` references `events`
- index on `[:user_id, :event_id], unique: true`

## bookmarks

| column name | data type | details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key          |
| user_id     |  integer  | not null, indexed, foreign key |
| event_id    |  integer  | not null, indexed, foreign key |
| created_at  |  datetime | not null                       |
| updated_at  |  datetime | not null                       |

- `user_id` references `users`
- `event_id` references `events`
- index on `[:user_id, :event_id], unique: true`
