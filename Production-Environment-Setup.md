## Deploying

Travis will automatically deploy to staging or production based on the branch. Make sure to run `bundle exec rake db:migrate` if needed after deployment.

## Dokku 

Currently used and required Dokku plugins (other than the defaults):

* [MySQL](https://github.com/dokku/dokku-mysql)
* [Redis](https://github.com/dokku/dokku-redis) (required by Sidekiq)
* [Sidekiq](https://github.com/bigboxsoftware/dokku-sidekiq)
* [Deploy Hooks](https://github.com/mlomnicki/dokku-deploy-hooks)
* ~~[dokku-git-rev](https://github.com/cjblomqvist/dokku-git-rev)~~ *Doesn't work...*

### Dokku Setup Steps

```bash
dokku apps:create brickhack-stage
dokku mysql:create brickhack-stage
dokku mysql:link brickhack-stage brickhack-stage
dokku redis:create brickhack-stage
dokku redis:link brickhack-stage brickhack-stage
dokku sidekiq:activate brickhack-stage
dokku config:set brickhack-stage \ [environment variables]
```

Where `[environment-variables]` is a list of all environment variables:

```bash
ENVIRONMENT="" \
GOOGLE_DRIVE_ACCESS_TOKEN="" \
GOOGLE_DRIVE_CLIENT_ID="" \
GOOGLE_DRIVE_CLIENT_SECRET="" \
GOOGLE_DRIVE_PUBLIC_FOLDER_ID="" \
GOOGLE_DRIVE_REFRESH_TOKEN="" \
ROLLBAR_ACCESS_TOKEN="" \
ROLLBAR_ENV="" \
SECRET_KEY_BASE="" \
SMTP_ADDRESS="" \
SMTP_PASSWORD="" \
SMTP_PORT="" \
SMTP_USER_NAME="" \ 
SKYLIGHT_AUTHENTICATION="" \
MLH_KEY="" \
MLH_SECRET="" \
DOKKU_DEPLOY_HOOKS_PREFIX=/app
```

### Nginx Config

Usually, there's no need to modify the nginx config for the apps. However, to do things like redirect `/gallery` to `/gallery/`, an nginx rule is needed.

1. Create the directory /$DOKKU_ROOT/$APP/nginx.conf.d/
2. Create a file inside the directory ending in `.conf`, such as `rewrites.conf`
3. Add any rules to it (see below)
4. Restart nginx: `dokku nginx:build-config $APP`

```
rewrite ^/gallery?$ http://$host/gallery/ permanent;
```

## Production Branches

By default, Dokku apps use the `master` branch. However, for apps such as our staging app, we use the `develop` branch. For this, we need to specify local & remote branches at the time we push:

`git push dokku develop:master`

## MySQL

### Database URL

By default, dokku-mysql sets the `DATABASE_URL` to use `mysql://`, but rails needs `mysql2://`. To do this:

1. Copy the current url: `dokku config:get brickhack-stage DATABASE_URL`
2. Set the url, but replace `mysql` with `mysql2`: `dokku config:set brickhack-stage DATABASE_URL=...`

### MySQL Timezone Tables (Groupdate)

**Update: Looks like dokku-mysql has timezone information by default, so this shouldn't be necessary.**

In order to support groupdate, timezone tables must be created.

```bash
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u $OPENSHIFT_MYSQL_DB_USERNAME -p mysql
```

## Environment Variables

Various services require environment variables to operate. These variables are set via Dokku's `dokku config:set ` tool.

### Resumes

Resumes are stored locally in development and on Google Drive in production using the [paperclip-googledrive](https://github.com/evinsou/paperclip-googledrive) gem.

1. Follow the instructions on [https://github.com/evinsou/paperclip-googledrive#google-drive-setup](https://github.com/evinsou/paperclip-googledrive#google-drive-setup) to retrieve the Client ID, Client Secret, Access Token, and Refresh Token.
2. Retrieve the folder ID of the folder to upload resumes to, commonly found in the URL of Google Drive. Ensure this folder has public permissions set.
3. Add the following environment variables:

```bash
GOOGLE_DRIVE_CLIENT_ID=""
GOOGLE_DRIVE_CLIENT_SECRET=""
GOOGLE_DRIVE_ACCESS_TOKEN=""
GOOGLE_DRIVE_REFRESH_TOKEN=""
GOOGLE_DRIVE_PUBLIC_FOLDER_ID=""
```

Then, update nginx's max upload size:
```bash
mkdir /home/dokku/myapp/nginx.conf.d/
echo 'client_max_body_size 2M;' > /home/dokku/myapp/nginx.conf.d/upload.conf
chown dokku:dokku /home/dokku/myapp/nginx.conf.d/upload.conf
sudo dokku ps:restart myapp
```

### SMTP Server

Currently, mails are queued via Sidekiq and then sent by Mandrill's servers. The following environment variables will be required, all of which are provided in Mandrill's settings.

```bash
SMTP_ADDRESS=""
SMTP_PORT=""
SMTP_USER_NAME=""
SMTP_PASSWORD=""
```

### Rollbar

Rollbar captures and notifies of errors in production, and requires a server-side access token.

```bash
ROLLBAR_ACCESS_TOKEN=""
ROLLBAR_ENV="" # staging or production
```

### Skylight

Skylight analyzes app performance and identifies pain points.

```bash
SKYLIGHT_AUTHENTICATION=""
```

### My MLH

My MLH provides us authentication & initial application information.

```bash
MLH_KEY=""
MLH_SECRET=""
```