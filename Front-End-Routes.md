# Front End Routes

# Navbar
A navbar is displayed across all pages of the app, and contains links to:
* `GET /users`
* `GET /users/signup`
* `GET /users/login`
* `GET /users/logout`
* `GET /songs`
* `GET /songs/new`

(BONUS)
* `GET /genres`

## `/users/login`
This page displays a log in form

Route to page:
* `GET /users/login`

Routes from page:
* `POST /users/login`

## `/users/signup`
This page displays a sign up form

Route to page:
* `GET /users/signup`

Routes from page:
* `POST /users/signup`

## `/users`
This page displays a table of all users

Route to page:
* `GET /users`

Routes from page: 
* `GET /users/:id`
