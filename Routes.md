# Routes

# Frontend Routes

* /login - login page
* /signup - sign up page
* /user/userId - user page
* /search - search page
* /main - filled with randomly generated albums
* /song/songId - individual song
* /album/albumId - individual album with songs of that album in it
* /playlist/playlistId - individual current users playlist
* /playlist - all of current users playlists

# Backend Routes
 *  ## users
     POST api/users - create user 
     GET api/user/id - get user 

*   ## session
     POST api/session - log in 
     DELETE api/session - log off

*   ## songs
     GET api/song/song_id - get single song

*   ## playlists
     GET api/playlists - get all playlist
     GET api/playlist/playlist_id - get playlist by id  
     POST api/users/user_id/playlists- post a playlist to a user
     PATCH api/users/user_id/playlist/playlist_id - update chosen playlist of current user
     DELETE api/playlist/playlist_id - delete certain playlist

    