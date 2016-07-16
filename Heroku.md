# Cloud torrent on Heroku

Free Heroku dynos have a few limitations:

* They can only be active for [18hrs in a 24hr period](https://devcenter.heroku.com/articles/dyno-sleeping).
   * Registering your heroku dyno with http://kaffeine.herokuapp.com will prevent it from sleeping during this 18 hour active period, though you must choose your dyno's "Bed time" accordingly.
   * Legacy dynos (made before mid-August 2015) don't have this restriction.
* They are forced to restart once every 24hrs.
* They have about 512MB of RAM. Exceeding this can crash the dyno.
* They have about 1GB of ephemeral disk. Exceeding this can crash the dyno. **Ephemeral meaning the disk will be wiped after every restart**.