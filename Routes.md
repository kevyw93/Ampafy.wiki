# Routes

Frontend Routes

/login - login page
/signup - sign up page
/user/userId - user page
/search - search page
/main - filled with randomly generated albums
/song/songId - individual song
/album/albumId - individual album with songs of that album in it
/playlist/playlistId - individual current users playlist
/playlist - all of current users playlists

Backend Routes
  users
    POST api/users - create user 
    GET api/user/id - get user 

  session
    POST api/session - log in 
    DELETE api/session - log off

  songs
    GET api/song/song_id - get single song

  playlists
    get api/playlists - get all playlist
    get api/playlist/playlist_id - get playlist by id  
    post api/users/user_id/playlists- post a playlist to a user
    patch api/users/user_id/playlist/playlist_id - update chosen playlist of current user
    delete api/playlist/playlist_id - delete certain playlist

    