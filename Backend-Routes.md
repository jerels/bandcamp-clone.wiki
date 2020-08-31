### Users
* **GET /api/users/:userId**: Gets a particular user back from the database.
* **POST /api/users**: Adds a user back to the database.

### Session
* **GET /api/sessions**: Logs a user in
* **DELETE /api/sessions**: Logs out a user

### Albums
* **GET /api/albums/:albumId**: Gets a particular album back from the database.

### Artist
* **GET /api/artists/:artistId**: Gets a particular artist back from the database.

### Song
* **GET /api/songs/:songId**: Gets a particular song back from the database.

### Comment
* **GET /api/comments/:albumId**: Gets back all of the comments associated with a particular album.
* **GET /api/comments/:userId**: Gets all of the comments for a particular user.
* **POST /api/comments/:albumId**: Creates a comment for a particular album in the database.
* **PUT /api/comments/:commentId**: Edits an existing comment