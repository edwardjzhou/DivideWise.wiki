# Database Schema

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
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null
user_id | integer | not null
group_id | integer | not null

## friendships (joins table for many users to many users)
ref: https://www.codedodle.com/2014/12/social-network-friends-database.html
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null
user_one_id | integer | not null
user_two_id | integer | not null
status | integer | not null (0 for pending; 1 for active)

## settled_transactions (to group, where neg values are what's owed)

Column Name | Data Type | Details
--- | --- | ---
id | integer | not null

## unsettled_transactions (to group)
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null