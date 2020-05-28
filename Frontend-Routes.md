## Frontend Routes

* Root
 * App
  * NavBar
  * (Main component)
  * Footer

### Main component (logged out)
* `/`
  * `Splash` (features)
* `/login`
  * `SessionForm`
* `/signup`
  * `NewUserForm`

### Main component (logged in)
* `/` User Home
  * Stock chart
  * News
  * Sidebar (displaying watchlist)

* `/stocks/`
 * Portfolio
  * StocksIndex 
* `/stocks/:id`
 * StocksShow
 * Relevant news
 * Sidebar (buy/sell/userData)