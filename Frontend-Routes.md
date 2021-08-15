## User:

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

**GET** `/playlists`

> Routes user to their playlists

**GET** `/playlists/:playlistId`

> Routes user to one of their specific playlists by ID


## Artists:

**GET** `/artists/:artistId`

> Displays a specific artist's page by ID


## Albums:

**GET** `/artists/:artistId/albums`

> Displays a directory of albums from a specific artist

**GET** `/artists/:artistId/albums/:albumId`

> Displays a specific album from a specific artist


## Genres:

**GET** `/genres`

> Displays a directory of genres

**GET** `/genres/:genreId`

> Displays a specific genre where you can browse either artists or songs from the genre

**GET** `/genres/:genreId/artists`

> Displays a directory of artists sorted by genre

**GET** `/genres/:genreId/songs`

> Displays a directory of songs sorted by genre








## ???:

**GET** `/artists`

> Displays a directory of artists sorted by genre

**GET** `/genres/:genreId/songs`

> Displays a directory of songs from a specific genre

**GET** `/genres/:genreId/songs/:songId`

> Displays a specific song from a specific genre


