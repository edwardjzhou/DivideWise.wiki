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

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## comments
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id            |    integer  |   not null, primary key|
| group_id     |    integer |  not null, foreign key |
| body   |    string  | not null  |
| created_at| datetime| not null|
| updated_at| datetime| not null|

## groups
| Column Name   | Data Type     | Details |
| ------------- |:-------------:| -------:|
| id            |    integer  |   not null, primary key|
| group_name     |    string |  not null, indexed |
| description   |    string  | not null  |
| created_at| datetime| not null|
| updated_at| datetime| not null|

## memberships (joins table for many users in 1 group and many groups for 1 user)
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
user_id | integer | not null, foreign key
group_id | integer | not null, foreign key
| created_at| datetime| not null|
| updated_at| datetime| not null|

## friendships (joins table for 1 user to many users)
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
user_one_id | integer | not null, foreign key
user_two_id | integer | not null, foreign key  (where user_two_id has to be greater than user_one_id)
status | integer | not null (0 for pending where user_one initiated; 1 for pending where user_two initiated; 2 for active; 3 for blocked)
| created_at| datetime| not null|
| updated_at| datetime| not null|

## settled_transactions (to group, where neg values were what was paid)
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
user_id | integer | not null, foreign key
group_id | integer | not null, foreign key
amount | integer | not null (in cents)
| settlementType | integer | not null (ex: 0 for cash; 1 by venmo)
| created_at| datetime| not null|
| updated_at| datetime| not null|

## unsettled_transactions (to group, where neg values are what's owed)
Column Name | Data Type | Details
--- | --- | ---
id | integer | not null, primary key
user_id | integer | not null, foreign key
group_id | integer | not null, foreign key
amount | integer | not null (in cents)
| created_at| datetime| not null|
| updated_at| datetime| not null|