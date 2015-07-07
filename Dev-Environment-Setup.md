For the Django project, there are a number of setup steps to take before we can start seeing the website in our local browser.


# Step 1: Python

Currently we are using python 2.7 for our project. Install it if you haven't already.

Then, download [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) and run it:

    `sudo python ez_setup.py`

This will install easy_install onto your computer. Use it to get virtualenv:

    `sudo easy_install virtualenv`

Finally, we are ready to do something interesting: create a sandbox for all the dependencies for this project.

    `virtualenv odetta  # this will create a virtualenv directory right where you are called "odetta"`
    `cd odetta`
    `source bin/activate  # you will learn to do this by habit every time you need to run your code`

Now you have a virtual environment, which means no matter what versions of python or its dependencies get installed onto your computer, you can always "source bin/activate" your virtualenv and the correct version of all software will still be there.

Speaking of which, let's install the dependencies, which are listed in a file called requirements.txt:

  `pip install -r requirements.txt`

Assuming all of those ran correctly, your python is now set up.

# Step 2: Postgres Database Setup

We are using the latest version of postgres. On MaxOs, the easiest thing to do is to download [Postgres.App](http://postgresapp.com), install it, and '''run it whenever you are working with Django'''. Otherwise you won't be able to connect to your local database. 

In order to use a few features, let's add the command line tools to our path:

`  # Add this to your ~/.bash_rc or ~/.profile, whichever one you use`
  `export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin`

We will need to create the database before we can use it. Open up a psql session, and then

`  CREATE DATABASE odetta;`
  
  `# connect to it if successful `
  `\connect odetta`
  
  `CREATE ROLE odetta_admin;`
  `ALTER ROLE odetta_admin PASSWORD 'createapasswordhere';`
  `GRANT ALL ON ALL TABLES IN SCHEMA public TO odetta_admin;`

# Step 3: Source code

We are using the fork method in github to do local development. Navigate to github.com and (assuming you are a contributor to [OdettaAnalytics](https://github.com/OdettaAnalytics) you should be able to fork the Gateway Repo into your own personal account. Then grab the source code:

`  cd <path to your new virtualenv>/odetta`
  `git clone https://github.com/<your github account>/Gateway`

Now you have all of the source code. For everyday dev work, you will update the '''forked''' repository with your changes,

`   git add <all the files you want to check in>`
   `git commit -m "message stating what you've done"`
   `git push origin`

Whenever enough progress has been made, and you are ready to publish the code to OdettaAnalytics, navigate to your forked repo on github.com and submit a '''pull request'''. The admin will test your code to make sure it is ready to merge into the master repo. 

# Step 4: Configuring Django

If all goes well, our Django project should work "out of the box." But there are settings that need to be enabled:

`  # create a local_settings.py file, which will override many defaults`
  `cp odetta/settings_local_template.py odetta/settings_local.py`

Now edit the file to have everything mostly uncommented, and enter the password for your odetta admin user: 

`  DATABASES = {`
      `'default': {`
          `'ENGINE': 'django.db.backends.postgresql_psycopg2', `
          `'NAME': 'odetta',                     `
          `'USER': 'odetta_admin',                     `
          `'PASSWORD': 'xxxx',                  `
          `'HOST': 'localhost',`
          `'PORT': '5432',          `
      `}`
  `}`
  
  `# turn off extra url prefix`
  `FORCE_SCRIPT_NAME = ''`
  
  `# re-route to local static files`
  `STATIC_URL = '/static/' `
  
  `# where to upload files`
  `STATIC_ROOT = ''`
  
  `# where "home" will point`
  `HOME_URL = '/'`
  
  `# absolute path to public data`
  `DATA_ROOT = '/path/to/Gateway/'`
  `# put public data into local /public_data/ directory`
  `DATA_DIR = '/public_data/'`
  
  `# absolute path to raw_data`
  `RAW_DATA_ROOT = '/path/to/Gateway'`
  `# put raw data into local /raw_data/ directory`
  `RAW_DATA_DIR = '/raw_data/'`
  
  `...and so on`

The defaults are made for the NERSC production environment, so we have to overwrite quite a few things here.

One last thing, the psql database you just created has no tables! Let's create them using Django's awesome ORM migration technology. Think of a migration as nothing more than a "database change." If you are changing the tables, or columns of a table, then it's a "schema migration," but if you're changing rows (the actual data), then it's called a "data migration." 

Even though we write ORM code in django to "change" the database, in reality, the django code and the psql database are two separate entities. So don't forget to create your migration files (./manage.py makemigrations) and apply them (./manage.py migrate) soon after you make the change. 

`  cd odetta`
  `# the following will make migration files if there are any updates to the models.py file`
  `./manage.py makemigrations odetta`
  `# the following will apply the migrations to the database`
  `./manage.py migrate odetta`

Now that this is complete, you are ready to run the Django server:

`  PORT=3344  # I recommend using a random port because the usual 8000 is overused.`
  `./manage.py runserver $PORT --noreload`

That's it! Just navigate your browser to http://localhost:3344 and see our code in action.

# Step 5: Adding data

Of course, we have no data yet. So let's add some eh? This part is not so easy; so I will update the wiki when it does become clear.