# Backend Routes

## `Users`
* `GET /api/users/:id` -returns the current user
* `POST /api/users` - signs up

## `Products`
* `GET /api/reviews` - returns all reviews for product (can filtered by search)
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - creates a new review
* `PATCH /api/reviews/:id` - edit existing review
* `DELETE /api/reviews/:id` - remove a review

## `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `Medication`
* `GET /api/medications` - returns all medications
* `GET /api/medications/:id` - returns a specific medication
* `POST /api/medications` - adds a new medication
* `PATCH /api/medications/:id` - edits a medication
* `DELETE /api/medication/:id` - removes a medication