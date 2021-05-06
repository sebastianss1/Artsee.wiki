## HTML
* GET / StaticPagesController#root

## API Endpoints
### `users`
* `GET /api/songs/:song_id/users` returns list of users that liked a particular song
* `GET /api/replies/:reply_id/users` returns list of users that liked a particular reply
* `GET /api/users/:id` - returns details of a single user, their songs, and their followed users and followers for the user's profile page
* `POST /api/users` - sign up a new user, returns current user information (the new user)
* `PATCH /api/users/:id` - edit a user (only when id is current user)
* `GET /api/users/search` - custom route, used with a query string, returns users matching a search for the search suggestions and people tab of the search results

Notes:

We make a custom route for search so we don't have to deal with too much conditional logic/too many different use cases for our index action

Here we made a choice to return follows information as part of a user profile information, though we could handle it like we do likes instead
Query string passed to index route for search will also include max number of results we want to return. A query will be made to populate search suggestions, which will be enough to populate the "people" section of the main search landing page. Additional request will be made if clicking "people" tab of the search page

### `session`
* `POST /api/session` - log in - returns current user information
* `DELETE api/session` - log out

### `songs`
* `GET /api/songs` - used with query string to indicate feed or explore, returns recent songs, either from the users the current user follows or from all users, along with some user information for the explore page or the feed
* `GET /api/songs/:id` - returns the information for a single song's page, including its replies and some user information for the song and each 

### `reply`
* `POST /api/songs` - creates a new song, returns that new song's information
* `PATCH /api/songs/:id` - edits a particular song, returns that song's new information
* `DELETE /api/songs/:id` - deletes a song, but does not delete its replies
* `GET /api/songs/search` - custom route, used with query string - searches contents of song for search string and returns matching songs with some user information

Note: Search will change if hashtag bonus is reached

### `replies`
* `GET /api/users/:user_id/replies` - returns a user's replies to populate the 'Songs & replies' tab of the user profile page
* `GET /api/replies/:id` - returns information for a particular reply, its parent song, and its replies as well as some user information for each
* `POST /api/songs/:song_id/replies` - creates a new reply for a song, returns information about the new reply and parent song
* `PATCH /api/replies/:id` - edits a particular reply and returns the reply's new information
* `DELETE /api/replies/:id `- deletes a reply

Note: We don't need route for GET /api/songs/:song_id/replies as that information will be returned as part of the GET /api/songs/:id request

### `likes`
* `GET /api/users/:user_id/likes` - returns song information and some user information of the liked songs for the 'likes' tab of the user profile page
* `POST /api/songs/:song_id/likes` - Like a song
* `POST /api/replies/:reply_id/likes` - Like a reply
* `DELETE /api/likes/:id` - Unlike a song or reply

### `follows`
