##  Schema

### Users
| name              | datatype  | details                     |   
|-------------------|-----------|-----------------------------|
| 'id'              | integer | not null, primary key     |   
| 'username'        | string  | not null, indexed, unique |   
| 'email'           | string  | not null, indexed, unique |   
| 'password_digest' | string  | not null                  |   
| 'session_token'   | string  | not null, indexed, unique |   

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many listings
* has_many favorites

### Listings

| name          | datatype  | details                 |
|---------------|-----------|-------------------------|
| 'id'          | integer   | not null, primary key   |   
| 'address'     | string    | not null                |   
| 'zip code'    | integer   | not null                |   
| 'beds'        | integer   | not null                |   
| 'baths'       | integer   | not null                |   
| 'price'       | integer   | not null                |   
| 'description' | string    | not null                |  
|               |           |                         | 

