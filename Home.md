Welcome to the heltour wiki!

Notes for developing on OSX

fab createdb does not work if you install postgres with homebrew.  The reason is 
there is no postgres user on the system.

Run `fab createdb` but look at the errors and then just run those commands manually without the `sudo -u postgres` part.

You need to install redis for cacheops and celery to work.

