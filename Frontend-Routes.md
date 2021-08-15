## User Routing:

**GET** `/`

> Routes user to their library

**GET** `/signup`

> Routes user to a signup form to register an account

**GET** `/login`

> Routes user to a login form to log into their account

**GET** `/library`

> Routes user to their personal library

**GET** `/users/:userId`

> Routes user to a specific user's library


## Playlists:

**POST** `/playlists`

> Creates a new playlist

**GET** `/playlists`

> Routes user to their playlists

**GET** `/playlists/:playlistId`

> Routes user to one of their specific playlists by ID

**PUT** `/playlists/:playlistId`

> Edits an existing playlist

**DELETE** `/playlists/:playlistId`

> Deletes an existing playlist