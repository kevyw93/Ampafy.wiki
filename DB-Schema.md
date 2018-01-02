# DB Schema
## Users
| Col Name      | Data Type     | Constraints|
| ------------- |:-------------:| ----------:|
| id            | int           | not null, primary key|
| username      | str           | not null, unique|
| password_digest| str          | not null|
| session_token | str           | not null, unique|
| profile_pic   | str           |           |


## Playlist
| Col Name      | Data Type     | Constraints|
| ------------- |:-------------:| ----------:|
| id            | int           | not null, primary key|
| title         | str           | not null   |
| user_id       | int           | not null|
| song_ids      |               | 
### Will belongs_to a user

## Songs
| Col Name      | Data Type     | Constraints|
| ------------- |:-------------:| ----------:|
| id            | int           | not null, primary key|
| title         | str           | not null   |
| author        | str           | not null   |
| playlist_id   | int           | not null   |
| album_id      | int           | not_null   |
### Will be retrieved through join tables
### Will belong to an album

### Albums
| Col Name      | Data Type     | Constraints|
| ------------- |:-------------:| ----------:|
| id            | int           | not null, primary key|
| title         | str           | not null, unique|
| img_url       | str           | not null|
### Will has_many songs association
