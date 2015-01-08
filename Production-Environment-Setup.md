## OpenShift Cartridges

Currently used and required cartridges for OpenShift:

* Ruby (1.9)
* MySQL
* Redis (required by Sidekiq)
* [Sidekiq](https://github.com/openshift-cartridges/openshift-origin-cartridge-sidekiq)

## Environment Variables

Various services require environment variables to operate. These variables are loaded via [dotenv-deployment](https://github.com/bkeepers/dotenv-deployment), in the `.env` file in the root of the repository on production.

The alternative to using `.env` is setting them via OpenShift's command line utility, but I feel this is easier to manage. We'll see how it goes.

### Resume Setup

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