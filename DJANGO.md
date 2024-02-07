Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. It follows the model-view-controller (MVC) architectural pattern. This pattern separates an application into three interconnected components, each with its own distinct responsibility:  
### Model:
* The Model represents the application's data and business logic.
* It is responsible for managing the data, processing user inputs, and responding to requests from the View and Controller.
* The Model notifies the View of any changes in the data, allowing the View to update itself accordingly.

### View:
* The View is responsible for presenting the data to the user and receiving user inputs.
* It displays the information from the Model to the user and sends user inputs to the Controller for processing.
* The View is passive and doesn't directly interact with the Model. Instead, it observes changes in the Model and updates its presentation accordingly.

### Controller:
The Controller handles user inputs and updates the Model accordingly.
It acts as an intermediary between the View and the Model, processing user actions and updating the data in the Model.
The Controller also updates the View based on changes in the Model.  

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

## Create a Django App:
Django projects are made up of apps, which are modular components that can be reused in other projects.   
To create a new app, run:  
```python
python manage.py startapp myapp
```  
This will create a new directory called myapp with its own set of files and folders.