### Users

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     | 
| username        | string    | not null, indexed         |
| name            | string    | not null                  | 
| location        | string    | not null                  |
| profile_img_url | string    | not null                  | 
| password_digest | string    | not null                  | 
| session_token   | string    | not null, indexed, unique | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  | 

### Songs

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     | 
| title           | string    | not null                  | 
| description     | string    | not null                  | 
| img_url         | string    | not null                  | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  |
| user_id	  | integer   | not null , foreign key    |

### Comments

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     |                  
| body            | text      | not null                  | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  |
| user_id	  | integer   | not null, foreign key     |

## Join tables

### User Comments

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     |                  
| comment_id      | integer   | not null, foreign key     | 
| user_id	  | integer   | not null, foreign key     |

### Track Comments

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     |                  
| comment_id      | integer   | not null, foreign key     | 
| track_id	  | integer   | not null, foreign key     |










