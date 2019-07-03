# **`Schema`**

## **`Users`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `username` | string | not null, indexed |
| `email` | string | not null, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **`Stories`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `title` | string | not null |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `Users`
* index on `author_id`

## **`Story Claps`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `story_id` | integer | not null, indexed, foreign key |
| `clapper_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `story_id` references `Story`
* `clapper_id` references `Users`
* index on [`clapper_id`, `story_id`], unique: true

## **`Tags`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `description` | string | not null |
| `story_id` | integer | unique, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `story_id` references `Stories`
* index on `story_id`

## **`Responses`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `body` | text | not null |
| `story_id` | integer | not null, indexed, foreign key |
| `author_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `story_id` references `Stories`
* `author_id` references `Users`
* index on [`author_id`, `story_id`], unique: true

## **`Response Claps`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `response_id` | integer | not null, indexed, foreign key |
| `clapper_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `response_id` references `Responses`
* `clapper_id` references `Users`
* index on [`clapper_id`, `response_id`], unique: true

## **`Follows`**
| Column name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `user_id` | integer | not null, indexed, foreign key |
| `follower_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `Users`
* `follower_id` references `Users`
* index on [`user_id`, `follower_id`], unique: true

# **`Associations`**

## **`Users`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `has_many :stories` | :id | :author_id | :Story |
| `has_many :story_claps` | :id | :clapper_id | :StoryClap |
| `has_many :responses` | :id | :author_id | :Story |
| `has_many :response_claps` | :id | :clapper_id | :ResponseClap |
| `has_many :follows` | :id | :user_id | :Follows |
| `has_many :users_followed` | :id | :follower_id | :Follows |
| `has_many :followers` | :id | 'through :follows' | :follower |
| `has_many :followees` | :id | 'through :users_followed' | :followee |

## **`Stories`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `belongs_to :user` | :id | :author_id | :User |
| `has_many :claps` | :id | :story_id | :StoryClap |
| `has_many :responses` | :id | :story_id | :Response |
| `has_many :tags` | :id | :story_id | :Tag |

## **`Story Claps`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `belongs_to :user` | :id | :clapper_id | :User |
| `belongs_to :story` | :id | :story_id | :Story |

## **`Responses`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `belongs_to :user` | :id | :author_id | :User |
| `belongs_to :story` | :id | :story_id | :User |
| `has_many :claps` | :id | :response_id | :ResponseClap |

## **`Response Claps`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `belongs_to :user` | :id | :clapper_id | :User |
| `belongs_to :response` | :id | :response_id | :Response |

## **`Followers`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `belongs_to :followee` | :id | :user_id | :User |
| `belongs_to :follower` | :id | :follower_id | :User |

## **`Tags`**
| Association | Primary Key | Foreign Key | Class Name |
| --- | --- | --- | --- |
| `belongs_to :story` | :id | :story_id | :Story |