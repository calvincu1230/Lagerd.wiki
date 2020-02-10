# Front End Routes
* Root
  * App
    * `Nav Component`
    * `Main Component` depending on current route/login status
    * `Footer` (Probably always same info, maybe my job sites)

## Main Component Renders
* /
  * Home site when not logged in with information about app/site, redirects to feed if logged in
* /feed (Protected)
  * Has all recent checkins
  * `CheckInIndexContainer`, `CheckInIndex`, `CheckinIndexItem`
* /signup (Auth)
  * Redirects from all pages except: (/, show pages) when not logged in
  * `SessionForm`
* /login
  * Login button or top form on header unless logged in
  * `SessionForm`
* /users/:userId
  * User Show Page (`ProfileComponent`)
  * `CheckinIndex`
    * Displays all of users Checkins (`CheckinItems`)
      * Every Checkin has a Comment Form
* /users/:userId/edit
  * `UserEditForm`
    * Can only edit their own profile.
* /user/:user_id/checkin/:checkinId
  * `CheckinShow`
    * Shows a more detail page for a specific checkin.
* /beer/:beerId
  * `BeerShow`
  * Modal `CheckinForm`
* /beers/new (Protected)
  * `BeerForm`
* /beer/:beerId/edit
  * `BeerEditForm`
* /breweries/:breweryId
  * `BreweryShow`
* /breweries/new (Protected)
  * `BreweryForm`
* /breweries/:breweryId/edit (Protected)
  * `BreweryEditForm`
* /breweries/:breweryId/beers
  * `BreweryBeerIndex`
    * `BreweryBeerItems`