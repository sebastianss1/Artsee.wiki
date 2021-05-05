# Postgres Database Schema



## *`users`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| name | string | not null, indexed |
| reason_for_using | string | not null, indexed |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `email, unique: true`
* index on `name`
* index on `session_token, unique: true`



## *`artworks`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| title | string | not null, indexed |
| year | integer | not null, indexed |
| artist name | string | not null, indexed |
| artist id | integer | not null, indexed, foreign key |
| dimensions | string | not null, indexed |
| medium | string | not null, indexed |
| category | string | not null, indexed |
| availability | boolean | not null, indexed |
| price | integer | not null, indexed |
| about | text |  |
| condition | string |  |
| signature | string |  |
| certificate of authenticity | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `title, artist name, dimensions, medium, availability, price, category `
* index on `[ title, artist id ], unique: true`
* `artist_id` references `artists`



## *`artists`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| birth year | integer | not null, indexed |
| nationality | string | not null, indexed |
| bio | text | |
| gallery id | integer | not null, indexed, foreign key |
| certificate of authenticity | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `name, birth year, nationality, gallery id`
* `gallery id` references `galleries`


## *`galleries + institutions`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| location | string | not null, indexed |
| website url | string |  |
| about | text |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `name, location`

## *`follows`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| follower id | integer | not null, indexed, foreign key |
| artist id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `[follower id, artist id], unique: true`
* `follower id` references `users`
* `artist id` references `artists`


## *`likes`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| liker id | integer | not null, indexed, foreign key |
| likeable id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `[likeable id, likeable type, liker id], unique: true`
* index on `liker id`
* `liker id` references `users`
* likeable id references `artwork`








