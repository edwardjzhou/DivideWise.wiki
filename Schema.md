# Database Schema

## `users`
| **Column Name**  | **Data Type**     | **Details** |
| ------------- |:-------------:| -------:|
| `id`            |    integer  |   not null, primary key|
| `username`       |     string |  not null, indexed, unique|
| `email`          |    string  |  not null, indexed, unique|
| `password_digest` |    string |not null|
| `session_token` | string| not null, indexed, unique|
| `created_at` | datetime| not null|
| `updated_at` | datetime| not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `comments`
| **Column Name**   | **Data Type**    | **Details** |
| ------------- |:-------------:| -------:|
| `id` | integer |   not null, primary key|
| `group_id` |    integer |  not null, foreign key |
| `body`|    string  | not null  |
| `created_at`| datetime| not null|
| `updated_at`| datetime| not null|

## `groups`
| **Column Name**   | **Data Type**     | **Details** |
| ------------- |:-------------:| -------:|
| `id`            |    integer    | not null, primary key |
| `group_name`    |    string     | not null, indexed |
| `description`   |    string     | not null |
| `created_at`| datetime | not null |
| `updated_at`| datetime | not null |

## `memberships`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `group_id` | integer | not null, foreign key |
| `created_at` | datetime| not null |
| `updated_at`| datetime| not null |

## `friendships`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
| `id` | integer | not null, primary key
| `user_one_id` | integer | not null, foreign key
| `user_two_id` | integer | not null, foreign key  (where user_two_id has to be greater than user_one_id)
| `created_at` | datetime| not null|
| `updated_at` | datetime| not null|

## `bills`
|**Column Name**| **Data Type**| **Details**|
--- | --- | ---
| `id` | integer | not null, primary key |
| `lender_user_id` | integer | not null, foreign key |
| `borrower_user_id` | integer | not null, foreign key |
| `amount` | integer | not null (in cents) |
| `settled` | boolean | not null
| `created_at` | datetime| not null |
| `updated_at` | datetime| not null |
