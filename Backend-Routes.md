## HTML
* GET / StaticPagesController#root

## API Endpoints
### `users`
* `POST /api/users` - sign up a new user, returns current user information (the new user)
* `PATCH /api/users/:id` - edit a user (only when id is current user)

### `session`
* `POST /api/session` - log in - returns current user information
* `DELETE api/session` - log out

### `artworks`
* `GET /api/artwork/:id` - returns the information for a single artwork page, including if the user likes the artwork or follows the artist
* `GET /api/artwork/search` - custom route, used with query string - searches contents of artwork for search string and returns matching artworks

### `artists`
* `GET /api/artist/:id` - returns the information for a single artist page, including if the user follows the artist
* `GET /api/artist/search` - custom route, used with query string - searches contents of artists for search string and returns matching artist(s)

### `galleries`
* `GET /api/gallery/:id` - returns the information for a single gallery page, including if the user follows the gallery
* `GET /api/gallery/search` - custom route, used with query string - searches contents of galleries for search string and returns matching gallery(s)

### `likes`
* `GET /api/users/:user_id/likes` - returns the current user's likes to populate their home page feed
* `POST /api/artwork/:artwork_id/likes` - Like an artwork
* `DELETE /api/likes/:id` - Unlike an artwork 


### `follows`

* `POST /api/users/:user_id/follows` - follow a user
* `DELETE /api/follow/:id` - unfollow a user
* `GET /api/:user_id/follows` returns list of artists that current user follows
