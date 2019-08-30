`Users`

| `column name`     | `data type` | `details`                       |
|-------------------|-------------|---------------------------------|
| id                | integer     | not null, primary key, indexed  |
| username          | string      | not null, unique, indexed       |
| email             | string      | not null, unique, indexed       |
| session_token     | string      | not null, unique, indexed       |
| password_digest   | string      | not null                        |
| bio               | string      |                                 |
| follower_count    | integer     |                                 |
| followed_accts    | integer     |                                 |
| created_at        | datetime    | not null                        |
| updated_at        | datetime    | not null                        |

Notes:
  - has many: posts
  - has many: followers
  - has many: follows (follows many users)
  - has many: likes (liked posts)

`Posts`

| `column name` | `type`   | `details`                      |
|---------------|----------|--------------------------------|
| id            | integer  | not null, primary key, indexed |
| user_id       | integer  | not null, foreign key, indexed |
| body          | text     | not null                       |
| img_url       | text     | not null                       |
| like_count    | integer  |                                |
| created_at    | datetime | not null                       |
| updated_at    | datetime | not null                       |

Notes:
  - has one: author (this is the user_id)
  - has many: likes
  - has many: comments (do not live alone... nested resource???)

`Comments`

| `column name` | `type`     | `details`                  |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key, indexed |
| user_id     | integer  | not null, foreign key, indexed |
| post_id     | integer  | not null, foreign key, indexed |
| body        | text     | not null                       |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

Notes:
  - has one: author (this is the user_id)
  - has one: post (this is where the comment is posted)


`Likes`

| `column name` | `type`     | `details`                  |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key, indexed |
| user_id     | integer  | not null, foreign key, indexed |
| post_id     | integer  | not null, foreign key, indexed |
| created_at  | datetime | not null                       |
| updated_at  | datetime | not null                       |

Notes:
  - has one: liker (this is the user who liked the post)
  - has one: post (this the post that was liked)

`Followings`

| `column name` | `data type` | `details`                  |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key, indexed |
| follower_id | integer   | not null, foreign key, indexed |
| followed_id | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

Notes:
  - follower_id is the user who is following another user
  - followed_id is the user who is being followed