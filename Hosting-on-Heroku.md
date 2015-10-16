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

Set `REDIS_URL` to the value of `REDISCLOUD_URL`. There is an underlying gem that does not support using `REDIS_PROVIDER`.