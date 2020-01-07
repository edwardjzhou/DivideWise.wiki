# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user by user_id
* `GET /api/users/:username` - returns a user by username
* `POST /api/users` - signs up a user
### `session`
* `POST /api/session` - logs in
* `DELETE /api/session` - logs out
### `friendships`
* `POST api/friendships/` - creates a friendship for `current_user`
* `DELETE api/friendships/:id` - removes a friendship for `current_user`
* `GET api/friendships/` - gets all friendships for `current_user`
### `bills`
* `GET /api/bills` - gets all bills for `current_user`
* `GET /api/bills/:id` - returns bill of `bill_id` if `current_user` is a participant
* `POST /api/bills` - creates a bill
* `PATCH /api/bills/:id` - edits a bill
* `DELETE /api/bills/:id` - removes a bill; if payments exist on bill, reject delete request
### `payments`
* `POST /api/bills/:bill_id/payments` - creates a payment on a bill
* `GET /api/bills/:bill_id/payments` - gets all payments involved with `bill_id` bill contingent on current_user participating in `bill_id` bill
* Note: payments does not include a GET route because we will have these routes render the api/bills/show.json.jbuilder view. See Sample State.
### `comments`
* `POST /api/bills/:bill_id/comments` - creates a comment on a bill
* `DELETE /api/bills/:bill_id/comments/:id` - removes a comment on a bill
