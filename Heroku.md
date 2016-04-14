# Cloud torrent on Heroku

Free Heroku dynos have a few limitations:

* They can only be active for [18hrs in a day](https://devcenter.heroku.com/articles/dyno-sleeping) (24hr period). Legacy dynos (made before mid-August 2015) don't have this restriction.
   * Some people report that registering your heroku dyno with http://kaffeine.herokuapp.com will fix this though even this site reminds us "Starting August 15, 2015, Heroku requires all free applications to sleep for 6 hours every day". Give it a try though results may vary.
* They have about 512MB of RAM. Exceeding this can crash the dyno.
* They have about 1GB of ephemeral disk. Exceeding this can crash the dyno. Ephemeral means the disk is wiped after every restart.
* They are forced to restart once every 24hrs.