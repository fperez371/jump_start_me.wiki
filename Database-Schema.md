# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null,  unique, indexed         |         
| `password_digest` | string    | not null                  |
| `name`            | string    | not null                  |
| `image_url`       | string    |                           |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ has_many `donations`
  
## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | text      | not null                       |
| `name`               | string    | not null                       |
| `category`           | string    | not null                       |
| `proj_image_url`     | string    |                                |
| `creator_id`         | integer   | not null, indexed, foreign key |
| `goal_amt`           | integer   | not null                       |
| `deadline`           | datetime  | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`
+ index on `creator_id`
  
## `contributions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `backer_id`       | integer   | not null, indexed, foreign key |
| `proj_id`         | integer   | not null, indexed, foreign key |
| `donation`        | integer   | not null, indexed              |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `backer_id` references `users`
+ `proj_id` references `projects`
+ index on `backer_id`
+ index on `proj_id`
+ belongs_to `users`

## `stretch goals`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `proj_id`         | integer   | not null, indexed, foreign key |
| `total donations` | integer   | not null                       |   
| `goal`            | text      | not null                       |      
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `rewards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `proj_id`         | integer   | not null, indexed, foreign key |
| `reward_amt`      | integer   | not null                       |   
| `reward_description`     | text      | not null                       |      
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `proj_id` references `projects`


