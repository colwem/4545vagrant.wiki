Welcome to the 4545vagrant wiki!

Need to change readme to say `./bin/start ../config/vagrant.js`

## Starting the box and getting everything running

Start the box
```
vagrant up
vagrant ssh
```

tmux 
```
# create a new session
tmux new -s server

# reattach to the session
tmux a
```

Start web server

```
cd ~/heltour
source env/bin/activate
gunicorn --bind 0.0.0.0:8000 --timeout 120 --log-file .ignore/gunicorn.log --log-level debug --capture-output --reload heltour.wsgi
```

Start celery 
```
cd ~/heltour
source env/bin/activate
export HELTOUR_ENV=LIVE
celery -A heltour worker -B -f .ignore/celery.log --loglevel=DEBUG -Ofair --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

Start the api-worker server
```
cd ~/heltour
source env/bin/activate
gunicorn --capture-output --error-logfile .ignore/error-api.log -t 60 -w 1 -b 127.0.0.1:8880 heltour.live_api_wsgi
```

Start chesster
```
cd ~/Chesster
export 
```

Slack api tokens come from here https://api.slack.com/custom-integrations/legacy-tokens