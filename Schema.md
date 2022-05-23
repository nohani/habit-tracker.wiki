### `Users`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique, indexed     |
| email           | string    | not null, unique, indexed      |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique, indexed      |
| created_at      | datetime  | not null              |
| updated_at      | datetime  |              |

### `Tasks`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name           | string    | not null, unique, indexed     |
| user_id          | integer   | not null, foreign_key   |
| created_at  | datetime  | not null              |
| updated_at  | datetime  |                       |


### `Days`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| date    | date   | not null | |
| user_id          | integer   | not null, foreign_key   |
| task_id        | integer   | not null, foreign_key   |
| done | boolean | not null |
| created_at  | datetime  | not null              |
| updated_at  | datetime  |                       |
