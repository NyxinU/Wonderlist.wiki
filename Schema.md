# Database Schema
## users

| column name    | data type |        details         |
| ---------------| --------- | ---------------------- |
| id             | integer   | not null, primary key  |
| username       | string    | not null, indexed      |
| email          | string    | not null,indexed,unique|
| password_digest| string    | not null               |
| session_token  | string    | not null,indexed,unique|
| created_at     | datetime  | not null               |
| updated_at     | datetime  | not null               |

## lists

| column name    | data type |        details         |
| ---------------| --------- | ---------------------- |
| id             | integer   | not null, primary key  |
| title          | string    | not null,       |
| author_id      | integer   | not null,indexed,foreign key|
| created_at     | datetime  | not null               |
| updated_at     | datetime  | not null               |
* author_id reference users

## tasks


| column name    | data type |        details         |
| ---------------| --------- | ---------------------- |
| id             | integer   | not null, primary key  |
| title          | string    | not null               |
| list_id        | integer   |                |
| due            | date  |               |
| reward         | string    |                        |
| completed      | boolean   | not null               |
| created_at     | datetime  | not null               |
| updated_at     | datetime  | not null               |
* list_id references lists

