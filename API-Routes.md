# User Auth
### GET /auth
  * authenticates user
### POST /auth/login
  * Logs a user in
### GET /auth/logout
  * Logs a user out
### POST /auth/signup
  * Creates a new user and logs them in

# Users
### GET /users
  * Returns a list of all signed-up users
### GET /users/:userId
  * Returns a single user with userId

# Brands
### GET /brands
  * Returns a list of all brands
### POST /brands
  * Creates a new brand on /brands page
### PUT /brands/:brandId
  * Updates the brand in respect to its brandId
### DELETE /brands/:brandId
  * Deletes the server in respect to its brandId

# Reviews
### GET /brands/:brandId/reviews
  * Returns a list of all reviews on a specific brandId
### POST /brands/:brandId/reviews
  * Creates a new review of a brand with its respective brandId
### PUT /brands/:brandId/reviews/:reviewId
  * Updates the review with reviewId
### DELETE /brands/:brandId/reviews/:reviewId
  * Deletes the review with reviewId