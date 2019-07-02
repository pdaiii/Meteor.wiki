# **Database Schema**

# **`users`**
| column name | data type | details |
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

# **Stories**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| title | string | not null, unique |
| body | text |  |
| author_id | integer | not null, indexed, foreign key |
| tag_ids | integer | indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* author_id references Users
* tag_ids references Tags
* index on author_id
* index on tag_ids

# **Tags**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| story_id | integer | unique, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* story_id references Stories
* index on story_id

# **Story Tags**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| story_id | integer | not null, primary key | 
| tag_id | integer | not null, unique, primary key | 
* story_id references Stories
* tag_id references Tags
* index on [story_id, tag_id], unique: true

# **Responses**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| body | text | not null |
| story_id | integer | not null, indexed, foreign key |
| author_id | integer | not null, indexed, foreign key |
| clap_ids | integer | indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* story_id references Stories
* author_id references Users
* clap_ids references Claps
* index on [story_id, author_id], unique: true
* index on claps, unique: true

# **Follows**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| followee_id | integer | not null, indexed, foreign key |
| follower_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* followee_id references Users
* follower_id references Users
* index on [followee_id, follower_id], unique: true

# **Claps**
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key | 
| user_id | integer | not null, indexed, foreign key |
| story_id | integer | not null, indexed, foreign key |
| response_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* user_id references Users
* story_id references Stories
* response_id references Responses
* index on user_id
* index on story_id