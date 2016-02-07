# Introduction

The OCRopodium web app is an experimental front-end for OCR'ing using OCRopus and Tesseract.  It is extremely buggy, incomplete, and obviously comes with *no warranty of any kind.*  

However, if you want to hack it or play around, here's some notes on setting up.  Most things pertaining to a typical [Django](http://www.djangoproject.com) project apply here, but there are some particulars involving the [Celery task queue](http://www.celeryproject.org).

![http://ocropodium.cerch.kcl.ac.uk/wp-uploads/2012/05/preset-builder-300x248.png](http://ocropodium.cerch.kcl.ac.uk/wp-uploads/2012/05/preset-builder.png)

# Prerequisites

The following applies to setting up on Ubuntu 10.10, though other distros will probably work.  The most important dependency is [OCRopus](https://github.com/tmbdev/ocropy).

## Browsers

No attention has been paid to cross-browser compatibility yet.  Browser support is currently limited to:

 * Google Chrome 12 and later
 * Firefox 3.6 and later

## Install Iulib, OCRopus, and Ocroswig, and Ocropy

 * Install Ocropus 0.4.4 as described [here](InstallTranscript)

Ensure it works by starting a Python shell and importing the ocropus and iulib modules:

```python
02:15 PM > python
Python 2.6.6 (r266:84292, Sep 15 2010, 16:22:56) 
[GCC 4.4.5] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import iulib
>>> import ocropus
>>> 
```

## Packages to install via apt-get:

 * mysql-server
 * rabbitmq-server
 * python-setuptools
 * python-mysqldb
 * python-imaging
 * python-numpy
 * mercurial
 * git (for !VirtualEnv install only)

## Checking out the code:

Change directory to the path you'd like to store the code on and run:

```
hg clone https://ocropodium.googlecode.com/hg/ ocropodium
```

## Install dependencies using Pip and Virtualenv (recommended)

Virtualenv creates a self-contained Python environment so you don't have to install any obscure dependencies in your site path.  It is the recommended way to set up this app, but might require a bit more tinkering if things go wrong.  The way I do this (as explained [here](http://www.caktusgroup.com/blog/2010/04/22/basic-django-deployment-with-virtualenv-fabric-pip-and-rsync/)) is:

```
sudo apt-get install pip
sudo pip install virtualenv
sudo pip install virtualenvwrapper   # a set of shell functions extending virtualenv
mkdir ~/.virtualenvs                 # where your virtual environments will live
source /usr/local/bin/virtualenvwrapper.sh
mkvirtualenv ocr                     # create a virtualenv called 'ocr'
```

Then change into the Django project directory and, with your virtualenv set to 'ocr', run the 'bootstrap.py' script to install the extra dependencies:

```
cd ~/dev/ocropodium/ocradmin
workon ocr    # a virtualenvwrapper function
python ./bootstrap.py  # installs dependencies in ~/virtualenvs/ocr/
```


## Alternate method: install Python packages via easy_install:

If you don't want to bother with virtualenv, just use pip to install the packages listed in the requirements/apps.txt file.

## Database Setup:

The database settings are specified in the ocradmin/settings.py file.  At the moment they are:

 * User: ocr_testing
 * Pass: changeme
 * DB:   ocr_testing

Obviously these are not "production" settings.  Using your MySQL administration method of choice (I'm lazy and so prefer phpmyadmin), create the new database and user.  *Note*: the user must have structure privileges in order to create/delete the Django test database.

## Django setup

Change into the Django project directory "ocradmin".  

```
cd ocropodium/ocradmin
```

Create the database tables using the "syncdb" command:

```
python manage.py syncbd
```

Create an empty log file for the Celery daemon:

```
mkdir log
touch log/celeryd.log
```

Install the default models for OCRopus & Tesseract.  These are currently stored in the etc/defaultmodels directory and can be installed by running:

```
python manage.py adddefaultmodels
```

Install some default presets.

```
python manage.py importscripts nodelib/scripts/valid/*.json
```

Assuming all went well, run the Django unit tests.  This can take quite a while.

```
python manage.py test
```

Start the development server:

```
python manage.py runserver --traceback
```

In another shell, start the Celery daemon with two task queues, the default ("celery") and one called "interactive":

```
python manage.py celeryd -E -Q celery,interactive
```

Open http://localhost:8000 in Google Chrome and attempt to log in using your admin username/password.  Start debugging all the numerous things that probably don't work.