# Database Schema

## `users`
| **Column Name**  | **Data Type**     | **Details** |
| ------------- |-------------| -------|
| `id`            |    integer  |   not null, primary key|
| `username`       |     string |  not null, indexed, unique|
| `email`          |    string  |  not null, indexed, unique|
| `password_digest` |    string | not null |
| `session_token` | string| not null, indexed, unique|
| `created_at` | datetime| not null|
| `updated_at` | datetime| not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `friendships`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
| `id` | integer | not null, primary key
| `user_one_id` | integer | not null, foreign key
| `user_two_id` | integer | not null, foreign key 
| `created_at` | datetime| not null|
| `updated_at` | datetime| not null|

* `user_one_id` references `users`
* `user_two_id` references `users` 
* index on `[user_one_id, user_two_id], unique: true`
* validates `user_one_id` must be smaller than `user_two_id`

## `bills`
|**Column Name**| **Data Type**| **Details**|
--- | --- | ---
| `id` | integer | not null, primary key |
| `description` | string | not null |
| `lender_id` | integer | not null, foreign key |
| `borrower_id` | integer | not null, foreign key |
| `amount` | integer | not null (in cents) |
| `settled` | boolean | not null
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `lender_id` references `users`
* `borrower_id` references `users` 
* index on `lender_id`
* index on `borrower_id`

## `payments`
|**Column Name**| **Data Type**| **Details**|
--- | --- | ---
| `id` | integer | not null, primary key |
| `payer_id` | integer | not null, foreign key |
| `bill_id` | integer | not null, foreign key |
| `amount` | integer | not null (in cents) |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `payer_id` references `users`
* `bill_id` references `bills` 
* index on `bill_id`
* index on `payer_id`

## `comments`
| **Column Name**   | **Data Type**    | **Details** |
| ------------- |-------------| -------|
| `id` | integer |   not null, primary key|
| `user_id` | integer | not null, foreign key |
| `bill_id` |    integer |  not null, foreign key |
| `body`|    string  | not null  |
| `created_at`| datetime| not null|
| `updated_at`| datetime| not null|

* `bill_id` references `bills`
* `user_id` references `users`
* index on `bill_id`
* index on `user_id`
