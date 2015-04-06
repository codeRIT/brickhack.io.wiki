## Deploying

Travis will automatically deploy to staging or production based on the branch. Make sure to run `bundle exec rake db:migrate` if needed.

## OpenShift Cartridges

Currently used and required cartridges for OpenShift:

* Ruby (1.9)
* MySQL
* Redis (required by Sidekiq)
* ~~[Sidekiq](https://github.com/openshift-cartridges/openshift-origin-cartridge-sidekiq)~~ See below for manual startup

## Production Branches

By default, OpenShift apps use the `master` branch. However, for apps such as our staging app, we use the `develop` branch. However, Travis won't pick this up, and will try to deploy the `master` branch anyways.

To resolve this, change the app's deployment branch.

```bash
$ rhc app-configure --deployment-branch develop -a staging
```

## MySQL Timezone Tables (Groupdate)

In order to support groupdate, timezone tables must be created.

```bash
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u $OPENSHIFT_MYSQL_DB_USERNAME -p mysql
```

## Sidekiq Daemon

Currently, the Sidekiq cartridge doesn't run automatically like it should. As a result, the daemon must be started manually.

```bash
$ bundle exec sidekiq -d -L ~/app-root/logs/sidekiq_daemon.log
```

To check if sidekiq is running:

```bash
$ ps -ef | grep sidekiq | grep -v grep
```

To stop sidekiq:
```bash
$ ps -ef | grep sidekiq | grep -v grep | awk '{print $2}' | xargs kill -9
```

## Environment Variables

Various services require environment variables to operate. These variables are set via OpenShift's `rhc` tool.

### Bundler

Bundler **must** be configured to exclude `development` and `test` gems at this time. Currently, production runs on Ruby 1.9.3 but local development supports 2.0.0, which causes Gem conflicts. However even after this is fixed, production shouldn't bundle development or test gems anyways.

```bash
BUNDLE_WITHOUT="development test"
```

## Devise

Devise requires a secret and pepper key.

```bash
DEVISE_SECRET_KEY=""
DEVISE_PEPPER=""
```

### Resumes

Resumes are stored locally in development and on Google Drive in production using the [paperclip-googledrive](https://github.com/evinsou/paperclip-googledrive) gem.

1. Follow the instructions on [https://github.com/evinsou/paperclip-googledrive#google-drive-setup](https://github.com/evinsou/paperclip-googledrive#google-drive-setup) to retrieve the Client ID, Client Secret, Access Token, and Refresh Token.
2. Retrieve the folder ID of the folder to upload resumes to, commonly found in the URL of Google Drive. Ensure this folder has public permissions set.
3. Add the following lines to `.env`, filling in variables where appropriate:

```bash
GOOGLE_DRIVE_CLIENT_ID=""
GOOGLE_DRIVE_CLIENT_SECRET=""
GOOGLE_DRIVE_ACCESS_TOKEN=""
GOOGLE_DRIVE_REFRESH_TOKEN=""
GOOGLE_DRIVE_PUBLIC_FOLDER_ID=""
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
```