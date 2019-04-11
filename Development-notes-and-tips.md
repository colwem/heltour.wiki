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