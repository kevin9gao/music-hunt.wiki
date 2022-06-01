# Database Schema
## users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| full_name      | string    | not null              |
| created_at     | datetime  | not null              |
| hashedPassword | string    | not null              |
## songs
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| artistId   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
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
| name        | string    | not null              |
## songGenres
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| songId      | integer   | not null, foreign key |
| genreId     | integer   | not null, foreign key |
* `songId` references `songs` table
* `genreId` references `genres` table
