## OSX

### Installation

`fab createdb` does not work if you install postgres with homebrew.  The reason is 
there is no postgres user on the system.

Run `fab createdb` but look at the errors and then just run those commands manually without the `sudo -u postgres` part.

You need to install redis for cacheops and celery to work.

----

### User login

1. Create a lichess account to send mail from

2. Create a file called `lichess.conf` which contains
```
username
password
```
3. Add a `localhost:8000` to your Sites table
4. Add these lines to your `heltour/local/<hostname>.py` file
```
LICHESS_CREDS_FILE_PATH = 'path/to/lichess.conf' # Must be absolute path
LINK_PROTOCOL = 'http'
SITE_ID = <ID of localhost:8000 in your Sites table>
```

---
### Mail

Add this to your local config for development
```
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

---
### Celery

Run the live_wsgi server for api stuff to work.
```
export HELTOUR_ENV="api_worker"
celery -A heltour worker -B -f ~/heltour/celery.log -c 4 --loglevel=DEBUG -Ofair
```
celery has trouble working in vagrant.  Tips found here: https://github.com/pydanny/cookiecutter-django/issues/1793

Command to use: 
`celery -A heltour worker -B -f celery.log --loglevel=DEBUG -Ofair --scheduler django_celery_beat.schedulers:DatabaseScheduler`

---
### Slack

You need to create two development slacks. A main slack and an admin slack. 

#### Main slack

Model this after the lichess4545 slack. Create relevant channels. Create a bot integration. To create the bot integration you can click on chesster in lichess4545 then click settings.  At that page change the slack you are using in the upper right to your development slack.  Then add an integration and copy the settings (default should work).  You then use the key in chesster.

#### Admin slack

In the admin slack you need to create a bot integration and a webhook.  Create these the same way using the "click on chesster" technique.  Create two channels in this slack. #logging and #message-forwarding. Your webhook must point to #message-forwarding.

----

### Database

#### backup and restore a db.  
```
# dump
pg_dump -U heltour_lichess4545 heltour_lichess4545 > dump.sql
# restore
dropdb heltour_lichess4545
createdb -U heltour_lichess4545 heltour_lichess4545
psql -U heltour_lichess4545 -d heltour_lichess4545 dump.sql
```