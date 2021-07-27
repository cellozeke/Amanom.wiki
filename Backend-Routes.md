# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns user's order history and other information, only if id matches current user's
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `snacks`
* `GET /api/snacks` - returns relevant snacks (filtered by `data`/`params`)
* `GET /api/snacks/:id` - returns snack

### `orders`
* `GET /api/orders/:id` - returns an order
* `POST /api/orders` - creates an order (whenever the previous order is completed)
* `PATCH /api/orders/:id` - edits an order (completed)
* `DELETE /api/orders/:id` - deletes an order

### `order_items`
* `POST /api/order_items` - creates an order item
* `PATCH /api/order_items/:id` - edits an order item (quantity)
* `DELETE /api/order_items/:id` - deletes an order item

### `reviews`
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - deletes a review