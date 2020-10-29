# Welcome to the PythonDjangoResearch wiki!
* Setting up virtual environments on Ubuntu 18:04: [here](https://vsupalov.com/developing-with-python3-8-on-ubuntu-18-04/)
* Getting started with django  [here](https://docs.djangoproject.com/en/3.1/intro/tutorial01/)
* Looking for Django apps : [Django Apps and Packages](https://djangopackages.org/)

# Creating a new Project
* django-admin startproject ffl
* Start your project with: django-admin startproject ffl
* Confirm it is running by browsing to http://127.0.0.1:8000/
* You should see a message: The install worked successfully! Congratulations! on your browser screen.

# Creating the first App
* python manage.py startapp products # this is an application which will display available products.
* This creates a new products directory

# Creating the first view
* Add the following to the the view.py file in the products directory<br/>
` def index(request):`<br/>
    `return HttpResponse("You're at the products index.") `<br/>
* We now add a url to the urls.py to point to this view.<br/>
` urlpatterns = [`<br/>
    `path('', views.index, name='index'), `<br/>
`]`<br/>
* We then add a similar route from the site level url to the index page for the products view.

# Creating a model
* Add a class definition for our product model to models.py in the products directory<br/>
`class Product(models.Model): #we inherit the base model`<br/>
    `product_name = models.CharField(max_length=255)`<br/>
* register this application with the settings file by adding<br/>
`INSTALLED_APPS = [`<br/>
    `'products.apps.ProductsConfig',`<br/>
to the settings.py file<br/>

# Using a template
* To render the html page we use templates. We create products.html<br/>
`{% if products_list %}`<br/>
    `<ul>`<br/>
    `{% for product in products_list %}`<br/>
        `<li><a href="/products/{{ product.id }}/">{{ product.product_name }}</a></li>`<br/>
    `{% endfor %}`<br/>
    `</ul>`<br/>
`{% else %}`<br/>
    `<p>No products are available.</p>`<br/>
`{% endif %}`<br/>
* Add a route for this template to view.py file<br/>
`def index(request):`<br/>
    `products_list = Product.objects.order_by('?')[:5] #retrieve last 5 items randomly`<br/>
    `template = loader.get_template('products/products.html')`<br/>
    `context` = {<br/>
    `    'products_list': products_list,`<br/>
    `}`<br/>
    `logger.debug('Product Views:  ' + str(products_list.count()) )`<br/>
    `return HttpResponse(template.render(context, request))`<br/>

# Setting up the Admin Environment
* python manage.py createsuperuser
> *  admin/django_149
> *  python manage.py runserver
* To register a model with the admin class we can use <br/>
`from .models import Product`<br/>
`admin.site.register(Product)`<br/>
*  The site should be visible at; http://127.0.0.1:8000/admin/

# The Django Shell
* It is possible to launch an interactive shell for your project by using the command: _python manage.py shell_. This allows you to interact with you project and models on the command line.


# Create migrations
* python3 manage.py makemigrations # convert to sql commands in our database
* python3 manage.py makemigrations --dry-run # lets you see what the command will do, but does not actually do anything
* python3 manage.py showmigrations # tells us what migrations need to be applied
* python3 manage.py migrate (--plan) # sets up users groups and permissions table and alters some fields on those tables

# Security Considerations
* To prevent cross site scripting we use the { %% csrf_token %% } when posting data, if this is missing, django will throw an error.
* Generating a secret key use this [Generator](https://miniwebtool.com/django-secret-key-generator/)
* Add this to the GitPod and Heroku Environments or use two separate keys.

# PEP8 Coding guidelines
* [PEP8 Coding Guidelines](https://www.python.org/dev/peps/pep-0008/)

# Install PostgreSQL on Ubuntu
* [Guide for Ubuntu 18](https://phoenixnap.com/kb/how-to-install-postgresql-on-ubuntu)
* By default, the software creates a postgres user, once you successfully install the database system. This user account has the default ‘postgres’ role.
* Login to the database with: sudo su - postgres
* To open a PostgreSQL terminal do psql
* CREATE DATABASE ffl_database;
* Confirm creation with \list
* create user djangouser password 'djangouser90';
* GRANT ALL PRIVILEGES ON database ffl_database TO djangouser;
* connect to a database in psql with \c ffl_database or \connect ffl_database
* \dt will show all of the tables;
* Modifying the database config: use sudo locate pg_hba.conf then nano  /etc/postgresql/12/main/pg_hba.conf
* dumping the database: 
* Restarting the local instance: sudo service postgresql restart
* Execute the following \i command to run the SQL file: \i \path\TO\file_name.sql


# Setting up pgadmin
* sudo apt install pgadmin4-web
* sudo /usr/pgadmin4/bin/setup-web.sh
* Browse to http://127.0.0.1:34661/browser/
* Set a password: djangouser90
[Setting up pgadmin with Heroku](https://www.jhipster.tech/tips/028_tip_pgadmin_heroku.html)

# Creating database diagrams
* sudo apt install default-jre
* http://schemaspy.org/
* [Instructions for setting it up](https://stackoverflow.com/questions/3223770/tools-to-generate-database-tables-diagram-with-postgresql)
* Launching is as follows: java -jar schemaspy-6.0.0-rc2.jar -t pgsql -db database_name -host myhost:myport -u username -p password -o ./schemaspy -dp postgresql-9.3-1100.jdbc3.jar -s public -noads
* java -jar schemaspy-6.1.0.jar -t pgsql -db ffl_database -host 127.0.0.1:5432 -u djangouser -p djangouser90 -o ./schemaspy -dp ./postgresql-42.2.18.jar -s public -noads


# Interfacing PostreSQL to Django
* sudo apt-get install libpq-dev
* pip install psycopg2
* pip3 install psycopg2-binary
* Add the following definition to the settings.py file:<br/>
`DATABASES = {`<br/>
    `'default': {`<br/>
        `'ENGINE': 'django.db.backends.postgresql_psycopg2',`<br/>
        `'NAME': 'ffl_database', `<br/>
        `'USER': 'djangouser', `<br/>
        `'PASSWORD': 'djangouser90',`<br/>
        `'HOST': '127.0.0.1', `<br/>
        `'PORT': '5432',`<br/>
    `}`<br/>
`}`<br/>


# Logging in Django
* A guide to configuring logging is here: [Logging Configuration](https://docs.djangoproject.com/en/3.1/topics/logging/)
# Setting up for Heroku
* pip3 install gunicorn
* pip3 freeze --local > requirements.txt

# Setting up on Heroku
[Guide to setting up on Heroku](https://github.com/codingforentrepreneurs/Guides/blob/master/all/Heroku_Django_Deployment_Guide.md)
## Creating the Heroku Postgresql app
* heroku login -i
* heroku apps:create django-ffl-app --region eu
* checks its status with: heroku apps
* Now go to https://dashboard.heroku.com/apps/django-ffl-app/resources
* In the Add on section search for heroku-postgresql
* Install it then go to https://dashboard.heroku.com/apps/django-ffl-app/settings and click reveal config vars
* You can find the Database URL here and it will be something like; postgres://bmhukkzcvbrudo:f0...09b91a12d869da.........e90906bf522e82621b6a4b7a3...92d8a209@ec2-54-246-115-40.eu-west-1.compute.amazonaws.com:5..2/dcr08.......
* Now install pip3 install dj_database_url
* heroku config or heroku config -a django-ffl-app  will reveal the database string also
* Add the following to the top of the settings.py file: import dj_database_url
* Add the following definition for the postgreSQL cloud hosted database: <br>/
`DATABASES = {     'default':  dj_database_ur.parse('postgres://bmhu......do:f0efd09b91a1...............90906bf522e82621b6a4b7a3712c992d8a209@ec2-54-246-115-40.eu-west-1.compute.amazonaws.com:..32/dc......67p5k70')`
`}`<br>/
* Disable the requirement to collect static files: heroku config:set DISABLE_COLLECTSTATIC=1
* we now need to create a Procfile with the following content: <br>/
`web: gunicorn ffl.wsgi:application`<br>/
* Add the Heroku Hostname to our settings.py file: ALLOWED_HOSTS = ['django-ffl-app.herokuapp.com']"
* git add Procfile
* git add settings.py 
* git commit -m "Adding Procfile for Heroku and heroku hostname to allowed apps"
* we can now push to Heroku with: git push heroku master

## Connecting to Heroku Database from the Heroku CLI:
* heroku pg:psql
* It will select the default database
* You can issue SQL commands:  select product_name from public.products_product;
* A guide to using the cli is [Here](https://devcenter.heroku.com/articles/heroku-postgresql#using-the-cli)
* Dumping Database in plain Text format: [Here](https://stackoverflow.com/questions/22887524/how-can-i-get-a-plain-text-postgres-database-dump-on-heroku)
* 
# CRUD Operation
* [Single Model Records](https://www.webforefront.com/django/singlemodelrecords.html)
* [Many to Many Relationships](https://github.com/csev/dj4e-samples/blob/master/bookmany/models.py)

# MySQL
## Setting up MySQL with Python and Django
* sudo apt-get install libmysqlclient-dev
* sudo apt-get install libmysqlclient-dev python-dev
* pip3 install pymysql
* pip install mysqlclient

## Logging in to MySQL
* pip install mysqlclient
* sudo mysql -u root
* SHOW DATABASES;
* CREATE DATABASE ffl_database; #create a new database
* CREATE USER 'djangouser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'djangouser90';
* GRANT ALL ON ffl_database.* TO 'djangouser'@'localhost';
* Add the following to the settings.py<br/>
`DATABASES = {`<br/>
    `'default': {`<br/>
        `'ENGINE': 'django.db.backends.mysql',`<br/>
        `'OPTIONS': {`<br/>
            `'read_default_file': '/etc/mysql/my.cnf',`<br/>
        `},`<br/>
    `}`<br/>
`}`<br/>
* sudo nano /etc/mysql/my.cnf
* Add this:
`[client]`<br/>
`database = hello_world`<br/>
`user = djangouser`<br/>
`password = djangouser90`<br/>
`default-character-set = utf8`<br/>
* Restart the mysql server
* sudo systemctl daemon-reload
* sudo systemctl restart mysql
* MariaDB's Strict Mode fixes many data integrity problems in MariaDB, such as data truncation upon insertion, by escalating warnings into errors. It is strongly recommended you activate it. [See here](https://docs.djangoproject.com/en/3.1/ref/databases/#mysql-sql-mode): 


# GIT
## Adding the project to GIT
* git init
* git add .
* touch .gitignore (use template[Here](git remote add origin https://git@github.com:Jadeosull93/FitForLife.git))
* git commit -m "First Commit"
* git remote add origin https://git@github.com:Jadeosull93/FitForLife.git
* git remote -v 
