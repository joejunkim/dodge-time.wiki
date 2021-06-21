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
| name         | string     | not null, unique          |
| type         | string     | not null                  |
| description  | string     | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |

## `userGroups`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userId       | integer    | not null                  |
| groupId      | integer    | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |

* `userId` references `users` table
* `groupId` references `groups` table