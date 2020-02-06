# Front End Routes
* Root
  * App
    * Nav Component
    * Main Component depending on current route/login status
    * Footer? (Probably always same info, maybe my job sites)

## Main Component Renders
* /
  * Check site when logged out, haven't done that in forever
* /feed
  * checkinForm
* /signup
  * Redirects from all pages except / when not logged in
* /login
  * Login button or top form on header unless logged in
* /users/:userId
  * User Show Page (ProfileComponent)
  * CheckinIndex
    * Displays all of users Checkins (CheckinItems)
      * Every Checkin has a Comment Form
* /beer/:beerId
  * BeerShow
* /beers/new
  * beerForm
* /breweries/:breweryId
  * BreweryShow
* /breweries/new
  * breweryForm