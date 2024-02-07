## Introduction:
Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. It follows the model-view-controller (MVC) architectural pattern. This pattern separates an application into three interconnected components, each with its own distinct responsibility:   

`Model`:
* The Model represents the application's data and business logic.
* It is responsible for managing the data, processing user inputs, and responding to requests from the View and Controller.
* The Model notifies the View of any changes in the data, allowing the View to update itself accordingly.

`View`:
* The View is responsible for presenting the data to the user and receiving user inputs.
* It displays the information from the Model to the user and sends user inputs to the Controller for processing.
* The View is passive and doesn't directly interact with the Model. Instead, it observes changes in the Model and updates its presentation accordingly.

`Controller`:
* The Controller handles user inputs and updates the Model accordingly.
* It acts as an intermediary between the View and the Model, processing user actions and updating the data in the Model.
* The Controller also updates the View based on changes in the Model.  

## Install Django:
Django comes as a python package and can therefore be installed in any python environment.  
Ensure you have python installed  
create an isolated python environment. Python comes with the `venv` library which provides support for creating lightweight virtual environments. Having an isolated Python environment enables you to use different package versions for different projects. Create an isolated environment with the following command:  
```python
python -m venv my_env
```
Activate your environment:  
```python
my_env/bin/activate
```  
The shell prompt will include the name of the active environment enclosed in parentheses. You can deactivate your environment at any time with the `deactivate` command.  
Use the following command to install Django using pip:
```python
pip install django
```
Django will be installed in the Python `site-packages/` directory of your virtual environment. to test whether Django has been successfully installed:
* Run python on a terminal
* import Django
* ccheck its version  
```python
>>> import django
>>> django.get_version()
# '3.04'
```  

## Create a Django Project:
Use the following command to create a new Django project:  
```python
django-admin startproject mysite
```
This will a Django project with the name `mysite`. The project structure generated looks like this:
```  
mysite/   
   manage.py  
   mysite/  
      __init__.py   
      asgi.py  
      wsgi.py  
      settings.py  
      urls.py
```
`manage.py`:   
This is a command-line utility that allows you to interact with various aspects of the Django project, such as running development server, creating database tables, and more.  
It's used to perform administrative tasks and manage the Django project.  
  
`__init__.py`:   
An empty file that tells Python to treat the mysite directory as a python module.   
It can be empty or may contain package-level initialization code.  

`settings.py`:   
Configuration settings.  
It includes settings related to databases, middleware, templates, static files, and more.  
Developers customize this file to configure their Django project according to their requirements.  

`urls.py`:   
This file contains the URL patterns for your Django project.  
It defines how URLs are mapped to views in your application.  
URL patterns specify the structure of URLs and the views that should handle them.  

`asgi.py`:   
This file is used for ASGI (Asynchronous Server Gateway Interface) deployment.   
ASGI is a specification for asynchronous web servers to communicate with web applications.  

`wsgi.py`:  
This file is used for WSGI (Web Server Gateway Interface) deployment.  
WSGI is a specification that describes how a web server communicates with web applications.  

## Database Configuration:
The settings.py file contains configurations for your Django project. One crucial aspect is the database configuration. By default, Django is configured to use SQLite. If you plan to use a different database, you can modify the `DATABASES` setting in this file.   
Example with MySQL:  
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'big4auction',
        'USER': 'root',
        'PASSWORD': 'I$a80899819',
        'PORT': 3306,
        'HOST': '127.0.0.1'
    }
}
```  

Example with PostgreSQL:  
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'mydatabase',
        'USER': 'mydatabaseuser',
        'PASSWORD': 'mypassword',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```  

## Migrate Database:
After configuring the database, you need to apply migrations to create the necessary database tables. Run the following commands in your terminal:  
```python
python manage.py makemigrations
python manage.py migrate
```   
By applying migrations, the tables for the initial applications are created in the database.

## Create a Django App:
Django projects are made up of apps, which are modular components that can be reused in other projects.   
To create a new app, run:  
```python
python manage.py startapp myapp
```  
This will create a new directory called myapp with its own set of files and folders.    

## Registering the App:
Registering an app in the Django project involves adding the app's name to the INSTALLED_APPS setting in the settings.py file. This step is essential for Django to recognize and include the app in the project.  
Open the settings.py file in your Django project (mysite/settings.py). Locate the INSTALLED_APPS setting, and add the name of your app to the list. For example:  

```python
INSTALLED_APPS = [
    # ...
    'myapp',
    # ...
]
```  
## App File Structure
Here is an overview of the typical file structure of a Django app:  
```
myapp/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests/
        __init__.py
        test_models.py
    views.py
```  

`__init__.py`:  
An empty file that indicates to Python that the directory should be treated as a Python package.  

`admin.py`:  
This file is used for registering models with the Django admin interface. You can customize how your models appear in the admin panel by defining classes here.  

`apps.py`:  
Configuration for the app. It may include metadata about the app and can be customized if needed.  

`migrations/`:  
This directory contains database migration files generated by Django when you run python manage.py makemigrations. Migrations are used to evolve the database schema over time as your models change.  

`models.py`:  
This is where you define the data models for your app. Models represent database tables and define the fields and behaviors of the data.  

`tests/`:
This directory is meant for storing test files. You can create unit tests for your app to ensure its functionality.  

`views.py`:  
Here, you define the views that handle HTTP requests and return HTTP responses. Views process user input, interact with models, and return the appropriate response, often in the form of HTML content.  

In addition to these core files and directories, you might also see:  

`static/`:  
This directory is used to store static files (CSS, JavaScript, images) specific to the app.  

`templates/`:  
Used for storing HTML templates associated with your app's views. Django uses this directory to look for templates when rendering views.    

`middleware.py`:  
If your app includes custom middleware, you can place it in this file.  

`urls.py`:   
This file is used to define the URL patterns for your app. It specifies which views should be called for specific URLs.  

`forms.py`:  
Optionally used for defining Django forms associated with your models or views.  

`apps/`:  
If you have multiple apps in your project, you can create a directory called apps/ within your project and place each app in its own subdirectory. This is a common practice for larger projects to keep the project structure organized.    

## Run The Server:
Django comes with a lightweight web server to run your code quickly, without needing to spend time configuring the production server.  
When you run the django development server, it keeps checking for changes in your code. It reloads automatically, freeing you from manually reloading it after code changes. However it might not notice some actions such as adding new files to the project, so you will have to restart the server manually in these cases.  
Start the development server by typing the following command:  

```python
python manage.py runserver
```  

At this point, open `http://127.0.0.1:8000/` in your browser. You should see a page stating that the project is successfully running.  
If you look at the console, you will see that a `GET` request was performed by your browser.  
Each Http request and any errors that occur while running the development server will also appear in the console.  
You can run the Django development server on a custom host and port:  
```python
python manage.py runserver 127.0.0.1:8001
```  
This server is only intended for development and is not suitable for production use. In order to deploy Django in a production environment, you should run it as a WSGI application using a web server such as Apache, Gunicorn, uWSGI etc or as an ASGI application using a server like Uvicorn or Daphne.  

## Create a Simple View:
Open views.py in your app directory (myapp/views.py).  
Define a simple view function:  
```python
from django.shortcuts import render
from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello, Django!")
```  

## Create URLs:
Create a URL pattern for this view in urls.py (in your app directory)  

```python
from django.urls import path
from .views import index

urlpatterns = [
    path('', index, name='index'),
]
```  

Include the app's URLs in the project's urls.py (located in the project's main directory):   

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('myapp.urls')),  # Include the app's URLs
]
```  

## Important Settings
`DEBUG`:  
This setting controls whether Django is in debug mode. It should be set to False in a production environment for security reasons (avoids exposing sensitive project related data).  
If its set to True, Django will display displaye detailed error pages when an uncaught exception is thrown by your application.  

`ALLOWED_HOSTS`:  
Specifies a list of valid host/domain names for the production server. Set it to your domain when deploying to production.  

`DATABASES`:  
This setting defines the database configuration. Adjust the database engine, name, user, password, host, and port as per your requirements.  
There must always be a default database. The default confuguration uses SQLite3 database.    

`TIME_ZONE`:  
Set your project's time zone. For example, 'UTC' or 'America/New_York'.   

`STATIC_URL` and `STATIC_ROOT`:  
These settings define the URL and root directory for static files (CSS, JavaScript, images). Ensure proper configuration for static file serving in production.  

`INSTALLED_APPS`:  
This setting tells Django which applications are active for this site.  

`MEDIA_URL` and `MEDIA_ROOT`:  
Similar to static files, these settings define the URL and root directory for media files (uploads). Configure for production deployment accordingly.  

`TEMPLATES`:  
This setting defines the configuration for template engines. The default is usually fine, but you can customize it based on your needs.  

`MIDDLEWARE`:  
Middleware is a way to process requests globally before they reach the view. Django includes various built-in middleware. Review and modify as needed.  

`AUTHENTICATION_BACKENDS`:   

`LANGUAGE_CODE` and `USE_TZ`:  
Set the language code and whether to use time zone support.  

`ROOT_URLCONF`:  
Specifies the root URL configuration for the project. By default, it points to 'mysite.urls'.  

`WSGI_APPLICATION` and `ASGI_APPLICATION`:
These settings point to the application object used to run the ASGI/WSGI server. Typically, they point to 'mysite.wsgi.application' and 'mysite.asgi.application'.