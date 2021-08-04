## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              |  integer  | not null, primary key     |
| username        |   string  | not null, indexed, unique |
| password_digest |  string   | not null                  |
| session_token   |   string  | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## Business

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| business_id  | integer   | not null, primary key     |
| name         | string    | not null, indexed, unique |
| description  | text      |                           |
| img_url      | string    |                           |
| address      | string    | not null, unique          |
| hours        | string    | not null                  |
| categories   | string    | not null                  |
| stars        | float     | not null, indexed         |
| cost         | string    | not null, indexed         |
| review_count | integer   | not null                  |
| phone_number | string    |                           |
| created_at   | datetime  | not null                  |
| updated_at   | datetime  | not null                  |

* indexed on `name, unique: true`
* indexed on `stars`
* indexed on `cost`
* address `unique: true`

## Reviews

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| body             | text      | not null                       |
| rating           | integer   | not null                       |
| business_id      | integer   | not null, indexed, foreign key |
| reviewer_name    | string    | not null                       |
| reviewer_img_url | string    |                                |
| review_photos    | text      |                                |
| created_at       | datetime  |                                |
| updated_at       | datetime  |                                | 

* `business_id` references `business`
* index on `business_id`