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
* index on `reason_for_using`
* index on `session_token, unique: true`
* reasons for using incl: "buy art & design", "sell art & design", "research art prices", "learn about art"



## *`artworks`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| title | string | not null, indexed |
| year | integer | not null, indexed |
| artist_id | integer | not null, indexed, foreign key |
| description | string | not null, indexed |
| height_dimensions | float | not null, indexed |
| width_dimensions | float | not null, indexed |
| medium_id | string | not null, indexed |
| availability | boolean | not null, indexed |
| price | integer | not null, indexed |
| about | text |  |
| condition | string |  | // options incl: excellent condition, 
| signature | string |  |
| certificate of authenticity | boolean |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `title, artist_id, description, height_dimensions, width_dimensions, medium_id, availability, price, category `
* index on `[ title, artist id ], unique: true`
* `artist_id` references `artists`



## *`artists`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| birth year | integer | not null, indexed |
| death year | integer | |
| bio | text | |
| gallery id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `name, birth year, nationality, gallery id`
* `gallery id` references `galleries`
* Artists can be associated with many Galleries


## *`galleries + institutions`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| location | string | not null, indexed |
| about | text |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `name, location`
* Galleries can be associated with many Artists

## *`mediums`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `name`

## *`follows`*

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| follower id | integer | not null, indexed, foreign key |
| artist id | integer | not null, indexed, foreign key|
| followable id | integer | not null, indexed, foreign key|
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
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `liker id, unique: true`
* `liker id` references `users`



## BONUS
* Adding nationality to artist tables
* Creating shows / exhibitions table
* Creating contact section of the Gallery page that shows the website url, phone, address, and location on a map

