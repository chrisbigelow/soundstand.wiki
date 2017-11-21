# Routes

## Frontend Routes

* `/`
* `/login`
* `/signup`
* `/songs` - all songs, homepage
* `/users/username` - user profile
* `/songs/:songId` - song show
* `/songs/upload` - upload a song

## API Endpoints

### **`users`**
* `POST /api/users` - sign up
* `GET /api/users/:id` - get user


### **`songs`**

* `GET /api/songs` - get all songs for homepage
* `GET /api/songs/:id `- returns song
* `POST /api/songs` - uploads a song
* `PATCH /api/songs/:id` - edit a song (only available if current_user is song owner)
* `DELETE /api/songs/:id` - remove a song (only available if current_user is song owner)

### **`comments`**
* `GET /api/:user_id/comments` - get comments for user
* `POST /api/comments` - post a comment
* `DELETE /api/comments` - delete a comment (only available if current_user is comment author)

### **`session`**

* `POST /api/session` - creates session (login)
* `DELETE /api/session`- destroys session (logout)









