# Backend Routes 
## HTML 
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`   
* `GET/api/users` - returns the users profile 
* `POST/api/users` - sign up page
* `POST/api/users/userId` - returns the current users profile page
### `sessions`
* `POST/api/session` - login 
* `DELETE/api/session` - logout
### `products` 
* `GET/api/products` - returns main product page listing all catergoies/shops/search
* `GET/api/products/productsId` - returns product page
### `cart_items`
* `GET/api/users/:userId/cart_items` - returns users cart_items
* `UPDATE/api/users/:userId/cart_items` - updates cart_items additions or removal
### `reviews` 
* `GET/api/users/userId/reviews` - returns a users reviews
* `POST/api/users/userId/reviews` - creating a new review
* `GET/api/products/productId/reviews` - returns the reviews of a product
* `GET/api/shops/shopId/reviews` - returns the reviews of a shop
### `shops` 
* `GET/api/shops/shopId` - returns a shop page
* `POST/api/users/shops/shopId` - user creates a new shop
* `UPDATE/api/users/shops/shopId` - user updates shop