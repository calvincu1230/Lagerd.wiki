## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| birth_date      | date      | not null
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| image_url       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Checkins
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| beer_id     | integer   | not null, indexed, foreign key |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Beers
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| name        | string    | not null, indexed, foreign key, unique |
| brewery_id  | integer   | not null, indexed, foreign key         |
| img_url     | string    | not null                               |
| style       | string    | not null                               |
| abv         | string    | not null                               |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

## Breweries
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| img_url     | string    | not null                  |
| location    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Comments
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| body             | text      | not null                       |
| checkin_id       | integer   | not null, indexed, foreign key |
| author_id        | integer   | not null, indexed, foreign key |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

## Toasts
| column name | data type | details                                        |
|-------------|-----------|------------------------------------------------|
| id          | integer   | not null, primary key                          |
| user_id     | integer   | not null, indexed, foreign key unique per user |
| checkin_id  | integer   | not null, indexed, foreign key unique per user |
| created_at  | datetime  | not null                                       |
| updated_at  | datetime  | not null                                       |