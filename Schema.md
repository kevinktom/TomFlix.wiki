## **Database Schema**

### **users**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on email, unique: true
* index on session_token, unique: true

### **videos**
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| title          | string    | not null, indexed     |
| description    | text      | not null              |
| year           | integer   | not null              |
| maturity_rating| string    | not null              |
| runtime        | string    | not null              |
| video_type     | string    | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
* index on title
* video_type default can be "Movie"

### **genres**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| video_id    | integer   | not null, indexed     |
| genre_id    | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on video_id and genre_id
* Joins Table

### **video_genres**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre       | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* index on genre

### **my_lists**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed         |
| video_id    | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on user_id
* index on video_id, unique: true