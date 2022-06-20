# Backend Routes

## `Users`
* `GET /users/:id` -returns the current user
* `POST /users` - signs up

## `Companies`
* `GET /medsy/companies` - returns all companies
* `POST /medsy/companies` - adds a company

## `Session`
* `POST /medsy/session` - log in
* `DELETE /medsy/session` - log out

## `Medication`
* `GET /medsy/medications` - returns all medications
* `GET /medsy/medications/:id` - returns a specific medication
* `POST /medsy/medications` - adds a new medication
* `PATCH /medsy/medications/:id` - edits a medication
* `DELETE /medsy/medication/:id` - removes a medication