# Routes

# Frontend Routes

* /login - login page
* /signup - sign up page
* /user/userId - user page has all the user's playlist
* /search - search page
* /main - filled with all users playlist
* /album/albumId - individual album with songs of that album in it
* /playlist/playlistId - individual users playlist


# Backend Routes
 *  ## users
     POST api/users - create user 
     GET api/user/id - get user 

*   ## session
     POST api/session - log in 
     DELETE api/session - log off

*   ## songs
     GET api/album/album_id - get album

 *  ## search
     create controller with index action to match params

*   ## playlists
     GET api/playlist/playlist_id - get playlist by id
     POST api/users/user_id/playlists- post a playlist to a user
     PATCH api/users/user_id/playlist/playlist_id - update chosen playlist of current user
     DELETE api/playlist/playlist_id - delete certain playlist

    