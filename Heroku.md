# Cloud torrent on Heroku

Free Heroku dynos have a few limitations:

* They can only be active for [18hrs in a day](https://devcenter.heroku.com/articles/dyno-sleeping) (24hr period). Legacy dynos (made before November 2015) don't have this restriction.
* They have about 512MB of RAM. Exceeding this can crash the dyno.
* They have about 1GB of ephemeral disk. Exceeding this can crash the dyno. Ephemeral means the disk is wiped after every restart.
* They are forced to restart once every 24hrs.