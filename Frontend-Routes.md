# User-facing routes

## `/login`
This page displays a log in form
  * `GET /login`
  * `POST /login`

## `/signup`
This page displays a signup form.

  * `GET /signup`
  * `POST /signup`

If the user is logged in, the main home page will display instead of the login or sign up page. After a user is logged in, the user can create/read/update/delete their questions, answers, and comments without needing to refresh or reload the page.

## API routes

  * `GET /questions`
  * `POST /questions`
  * `PUT /questions/:id`
  * `DELETE /questions/:id`
  * `GET /answers`
  * `POST /answers`
  * `PUT /answers/:id`
  * `DELETE /answers/:id`