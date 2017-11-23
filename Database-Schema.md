### Users

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     | 
| username        | string    | not null, indexed         |
| name            | string    | not null                  | 
| location        | string    | not null                  | 
| password_digest | string    | not null                  | 
| session_token   | string    | not null, indexed, unique | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  |

profile picture: user `has_attached_file `

### Songs

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     | 
| title           | string    | not null                  | 
| description     | string    | not null                  | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  |
| user_id	  | integer   | not null , foreign key    |

song: song `has_attached_file`

song photo: song `has_attached_file`

### Comments

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     |                  
| body            | text      | not null                  | 
| created_at      | datetime  | not null                  | 
| updated_at      | datetime  | not null                  |
| user_id	  | integer   | not null, foreign key     |

## Join tables

### Song Comments

| column name     | data type | details                   | 
|-----------------|-----------|---------------------------| 
| id              | integer   | not null, primary key     |                  
| comment_id      | integer   | not null, foreign key     | 
| song_id	  | integer   | not null, foreign key     |










