# Front End Routes

## `/`
This page displays the home page

Route to page:
* `GET /`

Routes from page:
* Navbar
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

## `/songs`
This page displays a table of all songs

Route to page:
* `GET /songs`

Routes from page:
* `GET /songs/:id`
* `DELETE /songs/:id`
* `PUT /songs/:id`

## `/songs/new`
This page displays a form for uploading a new song

Route to page:
* `GET /songs/new`

Routes from page:
* `POST /songs`
