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

- ```username``` has a index and must be unique
- ```session_token``` has a index and must be unique
- has a ```private_profile``` column, so the user can choose if their profile is going to be public (anyone can see their posts) or private (only the ones that follow them will be able to see their posts). by default it will be set to public (**false** value)
- has_many photos
- has_many followers


# `posts`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```file```       | [tbd]     | not null                       |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```caption```    | text      |                                |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

- ```user_id``` has a index and is a foreign key to ```users``` table
- belongs_to a user
- has_many comments
- has_many reactions


# `reactions`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```post_id```    | bigint    | not null, indexed, foreign key |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```type```       | integer   | not null, default: 0           |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

- ```post_id``` and ```user_id``` have indices and are foreign keys to posts and users, respectively
- has a ```type```, which initially will be a "like" (type: 0) and later on can eventually be a "LOL", "dislike", "love it", "praying for you", etc.
- ```post_id``` and ```user_id``` must be a unique pair, so a user can react only once to a post
- belongs_to a user
- belongs_to a post


# `comments`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```post_id```    | bigint    | not null, indexed, foreign key |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```content```    | text      | not null                       |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

- ```post_id``` and ```user_id``` have indices and are foreign keys to posts and users, respectively
- a user can comment as many times as they want on a post
- belongs_to a user
- belongs_to a post


# `follows`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```user_id```    | bigint    | not null, indexed, foreign key |
| ```following```  | bigint    | not null, indexed, foreign key |
| ```status```     | string    | not null, default: "pending"   |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

- ```user_id``` and ```following``` have indices and are foreign keys both to ```users```
- has a ```status```, which by default will be "pending", so the user can accept or not a request to be followed - if their profile has a ```profile_private``` as "private"
- ```user_id``` and ```following``` must be a unique pair, so a user can follow another user only once