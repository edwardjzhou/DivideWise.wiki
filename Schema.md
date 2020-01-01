#Database Schema

## users
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id            |    integer  |   not null, primary key|
| username       |     string |  not null, indexed, unique|
| email          |    string  |  not null, indexed, unique|
| password_digest|    string |not null|
| session_token| string| not null, indexed, unique|
| created_at| datetime| not null|
| updated_at| datetime| not null|

index on username, unique: true
index on email, unique: true
index on session_token, unique: true


## groups
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id            |    integer  |   not null, primary key|
| name       |     string |  not null, indexed, unique|
| email          |    string  |  not null, indexed, unique|
| password_digest|    string |not null|
| session_token| string| not null, indexed, unique|
| created_at| datetime| not null|
| updated_at| datetime| not null|

|column name|	data type	|details|
|id	| integer|	|not null, primary key|
|name	|string |	|not null|
|description	|string|	not null, indexed, foreign key|
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|
|users references users
index on author_id

## memberships (joins table for many users in 1 group and many groups for 1 user)
Markdown | Less | Pretty
--- | --- | ---
id | integer | 
1 | 2 | 3

## friendships (joins table for many users to many users)
Markdown | Less | Pretty
--- | --- | ---
id | integer | 
1 | 2 | 3