# Postgres Database Schema

## *`Users`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| name | string | not null, indexed |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on email, unique: true
* index on name 
* index on session_token, unique: true 


## *`Artworks`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| title | string | not null, indexed |
| artist name | string | not null, indexed |
| artist id | integer | not null, indexed, foreign key |
| dimensions | string | not null, indexed |
| medium | string | not null, indexed |
| availability | boolean | not null, indexed |
| price | integer | not null, indexed |
| condition | string |  |
| signature | string |  |
| certificate of authenticity | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `title, artist name, dimensions, medium, availability, price `
* index on `{ title, artist id }`
* `artist_id` references `artists`

## *`Artists`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| title | string | not null, indexed |
| artist name | string | not null, indexed |
| artist id | integer | not null, indexed, foreign key |
| dimensions | string | not null, indexed |
| medium | string | not null, indexed |
| availability | boolean | not null, indexed |
| price | integer | not null, indexed |
| condition | string |  |
| signature | string |  |
| certificate of authenticity | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `title, artist name, dimensions, medium, availability, price `
* index on `{ title, artist id }`
* `artist_id` references `artists`





