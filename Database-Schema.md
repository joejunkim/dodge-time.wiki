## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userName     | string     | not null, unique          |
| email        | string     | not null, unique          |
| hashPassword | string     | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |

## `groups`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| type         | string     | not null                  |
| description  | string     | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |