## Users:

**POST** `/api/users`

> Creates a new user when they sign up

**GET** `/api/users/:userId`

> Reads a user's information by ID

**PUT** `/api/users/:userId`

> Edits a user's information by ID

**DELETE** `/api/users/:userId`

> Deletes a user by ID


## Playlists:

**POST** `/api/playlists`

> Creates a new playlist

**GET** `/api/users/:userId/playlists`

> Gets playlists for a user

**GET** `/api/playlists/:playlistId`

> Gets a playlist by ID for a user

**PUT** `/api/playlists/:playlistId`

> Updates a playlist by ID for a user

**DELETE** `/api/playlists/:playlistId`

> Deletes a playlist by ID for a user


## Artists:

**GET** `/api/artists`

> Read a list of artists sorted by follower count

**GET** `/api/artists/:artistId`

> Read a specific artist by ID

**GET** `/api/genres/genreId/artists`

> Read a list of artists from a specific genre


## Albums:

**GET** `/api/artists/:artistId/albums`

> Reads all albums of an artist

**GET** `/api/albums/:albumId`

> Reads a specific album by ID 

**GET** `/api/users/:userId/albums`

> Reads albums a user added to their library


## Songs:

**GET** `/api/genres/:genreId/songs`

> Reads all songs of a specific genre

**GET** `/api/songs/:songId`

> Reads a specific song by ID


## Genres:

**GET** `/api/genres`

> Reads all the genres

**GET** `/api/genres/:genreId`

> Reads a specific genre ID








