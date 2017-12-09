## Development Setup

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