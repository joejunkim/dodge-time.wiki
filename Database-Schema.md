## `DB Diagram`

* https://dbdiagram.io/d/60d015d40c1ff875fcd5af94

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
| ownerId      | integer    | not null                  |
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

## `events`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| name         | string     | not null, unique          |
| type         | string     | not null                  |
| date         | date       | not null                  |
| capacity     | integer    | not null                  |
| description  | string     | not null                  |
| hostId       | integer    | not null                  |
| groupId      | integer    | not null                  |
| venueId      | integer    | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |

* `hostId` references `users` table
* `groupId` references `groups` table
* `venueId` references `venues` table

## `rsvps`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| userId       | integer    | not null                  |
| eventId      | integer    | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |

* `userId` references `users` table
* `eventId` references `events` table

## `venues`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| name         | string     | not null                  |
| address      | string     | not null                  |
| city         | string     | not null                  |
| state        | string     | not null                  |
| zipCode      | integer    | not null                  |
| createdAt    | timestamp  | not null                  |
| updatedAt    | timestamp  | not null                  |