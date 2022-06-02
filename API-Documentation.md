# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Songs (BONUS)
* A logged in user may delete their own tracks without causing a redirect or refresh
    * `DELETE /songs/:id`
* A logged in user may update their own tracks without causing a redirect or refresh
    * `PUT /songs/:id`

## Comments
* A logged in user may delete their own comments without causing a redirect or refresh
    * `DELETE /comments/:id`
* A logged in user may update their own comments without causing a redirect or refresh
    * `PUT /comments/:id`

## Upvotes (BONUS)
* A logged in user may remove their own upvotes without causing a redirect or refresh
    * `DELETE /songUpvotes/:id` or `DELETE /commentUpvotes/:id`
