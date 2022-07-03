# PostGres Database Schema

## `users`
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `username`        | string    | not null                  |
| `fourdigit_id`    | integer   | not null                  |
| `usertype`        | string    | not null                  |
| `status`          | string    | not null                  |
| `bio`             | string    |                           |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `[username, fourdigit_id], unique: true`
* index on `session_token, unique: true`
* has_many `users` as `friends`
* has_many `conversations` through `conversations_joined`
* has_many `servers_joined`
* has_many `servers` through `servers_joined`
* has_many `servers` as `servers_owned`
four digit id must have 4 digits and all are numbers from 0-9



## `servers`
| Column Name   | Data Type | Details                                   |
|---------------|-----------|-------------------------------------------|
| `id`          | integer   | not null, primary key                     |
| `server_link` | string    | not null, indexed, unique                 |
| `name`        | string    | not null                                  |
| `owner_id`    | integer   | not null, indexed, foreign_key            |
| `created_at`  | datetime  | not null                                  |
| `updated_at`  | datetime  | not null                                  |

* index on `server_link, unique: true`
* index_on `owner_id`
* has_many `servers_joined`
* has_many `users` through `servers_joined`
* has_many `channels`
* has_many `roles`
* belongs_to `user` as `owner`
(Not sure)
Maybe channel messages and stuff idk, for easier searches not sure yet. Maybe bots also in here. Banned users list?
Server_link may be optional, may just let everyone in

## `conversations`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user1_id`    | integer   | not null, indexed, foreign key |
| `user2_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `[user1_id, user2_id], unique: true`
* has_many `users` through `conversations_joined`
* has_many `messages`

## `servers_joined`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `server_id`   | integer   | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `belongs_to user`
* `belongs_to server`

## `channels`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed, unique      |
| `description`  | string    |                                |
| `server_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `server_id`
* index on `name, unique: true`
* has_many `messages`
* _Note: Might need category_

## `messages` 
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `content`     | string    | not null                       |
| `type`        | string    | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `location_id` | integer   | not null, indexed, foreign key |
| `type`        | string    | not null                       |
| `pinned`      | boolean   |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `author_id, location_id`
* once search bar implemented, author_id will need an index for faster search-up. maybe content does too
* set pin default to be false, and also make sure its in true/false
* limit on body?


### Notes
- Emojis/Images/Reactions/Replies/Pins/Channel Categories
- pinned is bool on message