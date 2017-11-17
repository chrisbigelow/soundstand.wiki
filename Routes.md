# Routes

## Frontend Routes

* `/login`
* `/signup`
* `/songs - all songs, homepage`
* `/users/:userId - user profile`
* `/songs/new - create a chirp`
* `/songs/:songId - song show`
* `/songs/:songId/edit - update a songs info`

## API Endpoints

### **`users`**
* `POST /api/users` - sign up
* `GET /api/users` - get users


### **`songs`**

* `GET /api/songs` - get all songs
* `GET /api/songs/:id `- returns song
* `POST /api/songs` - creates a song
* `PATCH /api/songs/:id` - edit a song
* `DELETE /api/songs/:id` - remove a song

### **`comments`**
* `GET /api/:user_id/comments` - get comments for user
* `POST /api/comments` - post a comment








