# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user
* `POST /api/users` - signs up a user
### `session`
* `POST /api/session` - logs in
* `DELETE /api/session` - logs out
### `friendships`
* `POST api/friendships/` - creates a friendship
* `DELETE api/friendships/:id` - removes a friendship
### `bills`
* `GET /api/bills` - returns index of bills
* `GET /api/bills/:id` - returns a bill
* `POST /api/bills` - creates a bill
* `PATCH /api/bills/:id` - edits a bill
* `DELETE /api/bills/:id` - removes a bill
### `payments`
* `POST /api/bills/:bill_id/payments` - creates a payment on a bill
* Note: payments does not include a GET route because we will have these routes render the api/bills/show.json.jbuilder view. See Sample State.
### `comments`
* `POST /api/bills/:bill_id/comments` - creates a comment on a bill
* `DELETE /api/bills/:bill_id/comments/:id` - removes a comment on a bill
