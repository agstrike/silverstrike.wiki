# Setup instructions


## Development setup

You should start by cloning the repository. We will assume you're cloning to `~/dev/silverstrike`.

The first step is to setup a virtual environement and install the required dependencies:

```
cd ~/dev/silverstrike/demo
python3 -m venv env
pip install Django django-widget-tweaks python-dateutil django-allauth
```

Before running SilverStrike you will need to setup a database and the first user account:

```
cd ~/dev/silverstrike/demo
source env/bin/activate
python manage migrate
python manage createsuperuser
```

You can then proceed to run the builtin development server:
```
cd ~/dev/silverstrike/demo
source env/bin/activate
python manage runserver
```

You should now be able to access Silverstrike over http://localhost:8000

## Production setup

Currently Silverstrike isn't published on Pypi yet, so you should install it from git. I recommend cloning to `/srv/webapps/silverstrike`.


To actually use it in production I recommend using uwsgi and nginx.
Below are two short config files for uwsgi and nginx that you can use to get your instance up and running

#### uwsgi.ini
```
[uwsgi]

chdir           = /srv/webapps/silverstrike
module          = demo.wsgi
virtualenv      = /srv/webapps/silverstrike/env

master          = true
processes       = 10
socket          = /run/uwsgi/silverstrike.sock
#chmod-socket   = 666

vacuum          = true
plugin          = python3

uid             = www-data
gid             = www-data
```
#### nginx.config
```
server {
	listen 80;
	listen [::]:80;
	server_name silverstrike.example.com;
	return 301      https://$server_name$request_uri;
}

server {
	listen 443;
	listen [::]:443;
	server_name silverstrike.example.com;

	ssl			on;
	## More ssl settings here...

	location /static {
		alias /srv/webapps/silverstrike/public/static;
	}

	location / {
		uwsgi_pass  unix:/run/uwsgi/silverstrike.sock;
		include     /etc/nginx/uwsgi_params;
	}
}
```
You can use the demo application to run, but you should modify a couple of settings in `demo/settings.py` first.

| Name | Description |
|-------|--------------|
| `SECRET_KEY` | Set it to a random string, this value is used internally by django and should be kept secret |
| `DEBUG` | setting it to `True` will allow you to know what's wrong if you're having difficulties, but you should set it to `False` once your instance is up and running. You might expose secret information if you set it to `True` |
| `ALLOWED_HOSTS` | Once you set `DEBUG` to `True` django will refuse to respond to requests that use a HOST header that's not included in this list. If you make Silverstrike available at 'https://silverstrike.example.com' include that value in the list |
| `DATABASES` | By default sqlite is used, which is ok for development, for a production setup I recommend using postgresql or mariadb. Refer to the Django docs on how to configure the databse. The link is provided in the settings file |
| `ACCOUNT_ADAPTER` | You will probably want to disable signup on your instance, since all users have access to all the data. You can do that by simply uncommenting the setting |
----------------------------

The development server is capable of serving all assets (stylesheets, images, javascript, ...) but is relatively slow in doing so. That's why in production (`DEBUG = False`) django doesn't serve them. That's why you need to collect all static files and make them accessible to the web server. Here is the code to set everything up:

```
cd /srv/webapps/silverstrike
python3 -m venv env
source env/bin/activate
pip install Django django-widget-tweaks python-dateutil django-allauth
python demo/manage migrate
python demo/manage.py collectstatic
python demo/manage createsuperuser
```

## Heroku deployment
[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/agstrike/heroku-app/tree/production)

You can use the button above to quickly create an instance with SilverStrike installed.

### Default user account
The instance automatically creates an admin account during deployment, if none is present.
The admin account is created with the following details with the username `admin` and password `adminpass`.

To change your password visit your instance and add `/admin` to the base url. This will get to you to the administration UI. Under `users` you should be able to change your username/password/email.