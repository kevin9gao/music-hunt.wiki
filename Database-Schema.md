# Database Schema
## users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| email          | string    | not null, unique      |
| username       | string    | not null, unique      |
| full_name      | string    | not null              |
| profilePic     | string    |                       |
| biography      | text      |                       |
| created_at     | timestamp  | not null              |
| hashedPassword | string    | not null              |
## songs
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| artistId    | integer   | not null, foreign key |
| albumArt    | string    |                       |
| description | text      |                       |
| created_at  | timestamp | not null              |
* `artistId` references `users` table
## songUpvotes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| songId      | int       | not null, foreign key |
* `userId` references `users` table
* `songId` references `songs` table
## genres
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
## songGenres
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| songId      | integer   | not null, foreign key |
| genreId     | integer   | not null, foreign key |
* `songId` references `songs` table
* `genreId` references `genres` table
## comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      |                       |
| userId      | integer   | not null, foreign key |
| songId      | integer   | not null, foreign key |
| created_at  | timestamp  | not null              |
| updated_at  | timestamp  | not null              |
* `userId` references `users` table
* `songId` references `songs` table
## commentUpvotes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| commentId   | integer   | not null, foreign key |
* `userId` references `users` table
* `commentId` references `comments` table