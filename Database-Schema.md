# Database Schema
## users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| full_name      | string    | not null              |
| created_at     | datetime  | not null              |
| hashedPassword | string    | not null              |