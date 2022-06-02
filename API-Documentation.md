# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Songs
* A logged in user may delete their own tracks without causing a redirect or refresh
    * `DELETE /songs/:songId`
* A logged in user may update their own tracks without causing a redirect or refresh
    * `PUT /songs/:songId`

## Comments
* A logged in user may delete their own comments without causing a redirect or refresh
    * `DELETE /songs/:songId`
* A logged in user may update their own comments without causing a redirect or refresh
    * `PUT /songs/:songId`

## Upvotes
* A logged in user may remove their own upvotes without causing a redirect or refresh
    * `DELETE /songs/:songId`
