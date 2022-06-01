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