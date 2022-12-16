# `users`

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | bigint    | not null, primary key     |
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
| ```id```         | bigint    | not null, primary key          |
| ```file```       | [tbd]     | not null                       |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```caption```    | text      |                                |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |


# `reactions`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```post_id```    | bigint    | not null, indexed, foreign key |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```type```       | integer   | not null, default: 0           |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |


# `comments`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```post_id```    | bigint    | not null, indexed, foreign key |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```content```    | text      | not null                       |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |


# `follows`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```following```  | bigint    | not null, indexed, foreign key |
| ```status```     | string    | not null, default: "pending"   |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |