# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### Users
- `GET /api/users` - Returns user information for displayed products and enables User Search feature.
- `POST /api/users` - Sign up new users.

### Session
- `GET /api/session` - Restore user session.
- `POST /api/session` - Log in to user account.
- `DELETE /api/session` - Log out of user account.

### Products
- `GET /api/products` - Returns relevant products (filtered by data/params).
- `GET /api/products/:id` - Returns details of a specific product.
- `POST /api/products` - Adds a new product to the inventory.
- `PATCH /api/products/:id` - Edit product details.
- `DELETE /api/products/:id` - Remove a product from the inventory.

### Carts
- `GET /api/carts` - Returns a list of user carts.
- `GET /api/carts/:id` - Returns details of a specific user cart.
- `POST /api/carts` - Creates a new user cart.
- `PATCH /api/carts/:id` - Updates a user cart.
- `DELETE /api/carts/:id` - Deletes a user cart.

### Cart Items
- `POST /api/cart_items` - Adds a product to the user's cart.
- `PATCH /api/cart_items/:id` - Updates the quantity of a product in the user's cart.
- `DELETE /api/cart_items/:id` - Removes a product from the user's cart.

### Reviews
- `GET /api/reviews` - Returns reviews for products.
- `GET /api/reviews/:id` - Returns details of a specific product review.
- `POST /api/reviews` - Adds a new review for a product.
- `PATCH /api/reviews/:id` - Edits a product review.
- `DELETE /api/reviews/:id` - Deletes a product review.
