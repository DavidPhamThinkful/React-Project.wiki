# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Questions
* A logged in user may get, add, edit, and delete their own questions without a refresh or redirect.
  * `GET /questions`
  * `POST /questions`
  * `PUT /questions/:id`
  * `DELETE /questions`


## Answers
* A logged in user may get, add, edit, and delete their own answers without a refresh or redirect.
  * `GET /answers`
  * `POST /answers`
  * `PUT /answers/:id`
  * `DELETE /answers`