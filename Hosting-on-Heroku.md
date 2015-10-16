It is possible to host shipit on Heroku using a free tier setup.

# Addons
* Heroku Postgres :: Database
* Memcached Cloud
* Papertrail
* Redis Cloud

# Environment Variables
Make sure to set the environment variables that you set during the initial setup of shipit.
* GITHUB_OAUTH_ID
* GITHUB_OAUTH_SECRET
* GITHUB_API_TOKEN

Additionally you will need
* HEROKU_API_KEY if you are planning on deploying to Heroku
* SHIPIT_HOST
* REDIS_URL set to the value of `REDISCLOUD_URL`. There is an underlying gem that does not support using `REDIS_PROVIDER`.

# Buildpacks
1. https://github.com/heroku/heroku-buildpack-ruby
2. https://github.com/perobertson/heroku-buildpack-ssh

The second buildpack will allow you to set a private ssh key of your choosing on the dynos, and set up the known hosts.