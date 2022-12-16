# `users`

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, unique, indexed |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, unique, indexed |
| ```name```            | string    | not null                  |
| ```e-mail```          | string    | not null                  |
| ```bio```             | string    |                           |
| ```profile_picture``` | [tbd]     |                           |
| ```private_profile``` | boolean   | not null, default: false  |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |


# `posts`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | integer   | not null, primary key          |
| ```file```       | [tbd]     | not null                       |
| ```user_id```    | integer   | not null, indexed, foreign key |
| ```caption```    | text      |                                |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |


# `reactions`

