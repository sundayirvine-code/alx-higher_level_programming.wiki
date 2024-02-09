## Introduction
Laravel is a free, open-source PHP web framework that follows the model-view-controller (MVC) architectural pattern. It was created by Taylor Otwell and first released in 2011. Laravel provides a robust and expressive syntax for web development, aiming to make the development process more enjoyable and efficient.  
Laravel reuses the existing components of different frameworks which helps in creating a web application.   

Key features of Laravel include:   
Modularity:  
Laravel provides 20 built in libraries and modules which helps in enhancement of the application. Every module is integrated with Composer dependency manager which eases updates.  

Eloquent ORM (Object-Relational Mapping):   
Laravel includes an elegant and intuitive ORM that allows developers to interact with databases using an object-oriented syntax, making database operations more convenient.  

Blade Templating Engine:   
Laravel uses the Blade templating engine, which provides a clean and concise syntax for creating views. Blade templates are compiled into plain PHP code for better performance.  

Artisan Console:   
Laravel comes with a command-line tool called Artisan, which provides various commands to help with tasks like database migrations, job scheduling, and code generation. It streamlines common development tasks.  

Middleware:   
Middleware in Laravel allows you to filter HTTP requests entering your application. It provides a convenient mechanism for making decisions about how to handle the request before it reaches the application's routes.

Routing:   
Laravel offers a simple and expressive way to define web routes. Routes are defined in the routes/web.php file, allowing developers to easily map HTTP requests to controllers.  

Authentication and Authorization:   
Laravel simplifies user authentication and authorization with built-in methods and features. It includes a flexible authentication system that can be easily customized to suit the application's needs.  

Dependency Injection and Service Container:   
Laravel utilizes a powerful IoC (Inversion of Control) container for managing class dependencies. This allows for better organization of code and promotes modular development.

Testing Support:   Laravel provides support for `PHPUnit`, making it easier for developers to write tests for their applications. The framework encourages test-driven development (TDD) practices.     

Configuration Management:  
A web application designed in Laravel will be running on different environments, which means that there will be a constant change in its configuration. Laravel provides a consistent approach to handle the configuration in an efficient way.    

Schema Builder:  
Schema Builder maintains the database definitions and schema in PHP code. It also maintains a track of changes with respect to database migrations.   

E-mail:
Laravel includes a mail class which helps in sending mail with rich content and attachments from the web application.   

Redis:  
Laravel uses Redis to connect to an existing session and general-purpose cache. Redis interacts with session directly.  

Queues:  
Laravel includes queue services like emailing large number of users or a specified Cron job. These queues help in completing tasks in an easier manner without waiting for the previous task to be completed.    

Event and Command Bus:  
Laravel 5.1 includes Command Bus which helps in executing commands and dispatch events in a simple way. The commands in Laravel act as per the application’s lifecycle.  

Modular development, also known as modular programming or modular design, is an approach to software development that involves breaking a system into smaller, independent, and interchangeable modules or components. Each module focuses on a specific aspect or functionality of the overall system, and these modules can be developed, tested, and maintained independently.  

Advantages of Laravel:  
* The web application becomes more scalable, owing to the Laravel framework.
* Considerable time is saved in designing the web application, since Laravel reuses the components from other framework in developing web application.
* It includes namespaces and interfaces, thus helps to organize and manage resources.  

Composer:  
Composer is a dependency manager for PHP, and it plays a crucial role in modern PHP development. It simplifies the process of managing and installing external libraries, frameworks, and tools in PHP projects.  
All the dependencies are noted in composer.json file which is placed in the source folder.  

## Installation
Install Composer:  
Before installing Laravel, ensure Composer is installed on your system. You can download it from https://getcomposer.org/download/.  

Check Composer Installation:  
Verify the installation of Composer by typing the `Composer` command in the command prompt.  

Create a New Laravel Project:  
Create a new directory for your Laravel project and navigate to it in the command prompt.  
Use the command `composer create-project laravel/laravel --prefer-dist` to install Laravel in the current directory. This installs the latest stable version of Laravel.    

Install a Specific Laravel Version (Optional):  
Optionally, you can install a specific version of Laravel. For example, `composer create-project laravel/laravel test dev-develop` installs Laravel version 5.7 from the develop branch.  

Start the Laravel Service:  
After installation, start the Laravel service using the command `php artisan serve`.   
 
Access Laravel in the Browser:  
Copy the provided URL (usually http://localhost:8000) and open it in a web browser. If the installation is successful, you'll see the Laravel welcome screen.
