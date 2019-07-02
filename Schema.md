# **Database Schema**

# **`users`**
| Column name | Data type | Details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# **`stories`**
| Column name | Data type | Details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| title | string | not null, unique |
| body | text | not null |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `author_id` references `users`
* index on `author_id`

# **`tags`**
| Column name | Data type | Details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| description | string | not null |
| story_id | integer | unique, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `story_id` references `stories`
* index on `story_id`

# **`responses`**
| Column name | Data type | Details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| body | text | not null |
| story_id | integer | not null, indexed, foreign key |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `story_id` references `stories`
* `author_id` references `users`
* index on [`story_id`, `author_id`], unique: true

# **`follows`**
| Column name | Data type | Details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| followee_id | integer | not null, indexed, foreign key |
| follower_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `followee_id` references `users`
* `follower_id` references `users`
* index on [`followee_id`, `follower_id`], unique: true

# **`claps`**
| Column name | Data type | Details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| user_id| integer | not null, indexed, foreign key |
| story_id | integer | not null, indexed, foreign key |
| response_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `user_id` references `users`
* `story_id` references `stories`
* `response_id` references `responses`
* index on `user_id`, unique: true
* index on [`story_id`, `response_id`], unique: true