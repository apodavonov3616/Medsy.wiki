# Backend Routes

## `Users`
* `GET /api/users/:id` -returns the current user
* `POST /api/users` - signs up

## `Companies`
* `GET /api/companies` - returns all companies
* `POST /api/companies` - adds a company

## `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `Medication`
* `GET /api/medications` - returns all medications
* `GET /api/medications/:id` - returns a specific medication
* `POST /api/medications` - adds a new medication
* `PATCH /api/medications/:id` - edits a medication
* `DELETE /api/medication/:id` - removes a medication