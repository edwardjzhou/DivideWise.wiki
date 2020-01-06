# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns user information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `expenses`
* `GET /api/expenses` - returns index of relevant expenses (filtered by data/params)
* `GET /api/expenses/:id` - returns an expense
* `POST /api/expenses` - creates an expense
* `PATCH /api/expenses/:id` - edits an expense
* `DELETE /api/expenses/:id` - removes an expense
### `transactions`
* `POST /api/expenses/:expense_id/` - make a transactional payment on the expense
* Note: transactions does not include a GET route because we will have these routes render the api/expenses/show.json.jbuilder view. See Sample State.