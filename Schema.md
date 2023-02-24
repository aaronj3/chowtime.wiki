# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null, indexed, unique |
| `last_name`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many restaurants`

  
## `restaurants`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `price_range`        | string    | not null, primary key          |
| `name`               | string    | not null                       |
| `cuisine`            | string    | not null                       |
| `neighborhood`       | string    | not null                       |
| `owner_id`           | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name, unique: true`
+ `owner_id` references `users`
+ `belongs_to users`
+ `has_many reservations`
  
## `reservations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `date`            | string    | not null                       | 
| `time`            | string    | not null                       | 
| `restaurant_id`   | integer   | not null, indexed, foreign key |
| `party_size`      | integer   | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `restaurant_id` references `restaurant`
+ index on `[:user_id, :restaurant_id], unique: true`
+ `belongs_to user`
+ `belongs_to restaurant`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `restaurant_id`   | integer   | not null, indexed, foreign key |
| `rating`          | integer   | not null                       |
| `body`            | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `restaurant_id` references `restaurant`
+ index on `[:user_id, :restaurant_id], unique: true`
+ `belongs_to user`
+ `belongs_to restaurant`
