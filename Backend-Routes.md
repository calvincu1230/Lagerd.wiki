# Backend Routes
## HTML
* GET `/ StaticPagesController#root` - Shows main feed if logged in.
## API Endpoints
### users
* GET `/api/users`- Returns all User information.
* GET `/api/users/:id` - Returns one Users information for show page.
* GET `/api/users/:userId/checkins` - Returns information on all checkins made by a User.
* POST `/api/users` - Creates a new User account.
* DELETE `/api/users/:id` - Deletes a Users account.
### session
* POST `/api/session` - Logs User in.
* DELETE `/api/session` - Logs User out.
### checkins
* GET `/api/checkins` - Returns all Checkin information for feed.
* GET `/api/checkins/:id` - Returns information on one Checkin for show page.
* PATCH `/api/checkins/:id` - Edits a Checkin.
* POST `/api/checkins` - Creates a new Checkin.
* DELETE `/api/checkins/:id` - Deletes a checkin.
### beers
* GET `/api/beers/:id` - Returns information on one Beer for show page.
* GET `/api/beers/:beerId/checkins` - Returns information on all checkins of a Beer.
* PATCH `/api/beers/:id` - Edits a Beer.
* POST `/api/beers` - Creates a new Beer.
### breweries
* GET `/api/breweries` - Gets information for all Breweries.
* GET `/api/breweries/:id` - Gets information for a Breweries show page.
* GET `/api/breweries/:breweryId/beers` - Gets information for all beers made by a Brewery.
* GET `/api/breweries/:breweryId/checkins` - Gets information for all checkins of beers made by a Brewery.
* POST `/api/breweries` - Creates a new Brewery.
### comments
* GET `/api/comments` - Returns all information for all Comments.
* GET `/api/comments/:id` - Returns information for one Comment.
* POST `/api/checkins/:checkin_id/comments/:id` - Creates a Comment on a Checkin.
* DELETE `/api/comments/:id` - Deletes a Comment.
### toasts
* POST `/api/checkins/:checkinId/toasts` - Toasts a Checkin.
* DELETE `/api/checkins/:checkinId/toasts` - Un-toasts a Checkin.