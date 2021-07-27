# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/user/:id` - returns user's order history and other information, only if id matches current user's
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `snacks`
* `GET /api/snacks` - returns relevant snacks (filtered by `data`/`params`)
* `GET /api/snack/:id` - returns snack

### `orders`
* `GET /api/orders/:id` - returns order
* `POST /api/orders` - creates an order
* `PATCH /api/order/:id` - edits an order
* `DELETE /api/order/:id` - deletes an order

### `order_items`
* `