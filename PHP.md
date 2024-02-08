## Introduction:
* PHP is a server scripting language, and a powerful tool for making dynamic and interactive Web pages.  
* PHP is an acronym for "Hypertext Preprocessor"    
* PHP files can contain text, HTML, CSS, JavaScript, and PHP code  

PHP is a general-purpose language. When it comes to the purpose of the programming languages, there are two main types: domain-specific and general-purpose languages. The domain-specific languages are used within specific application domains. For example, SQL is a domain-specific language. It’s used mainly for querying data from relational databases. And SQL cannot be used for other purposes. On the other hand, PHP is a general-purpose language because PHP can develop various applications.  

PHP is a cross-platform language. PHP can run on all major operating systems, including Linux, Windows, and macOS.    
You can use PHP with all leading web servers such as Nginx, OpenBSD, and Apache.   
Some cloud environments also support PHP like Microsoft Azure and Amazon AWS.   
PHP is quite flexible. It’s not just limited to processing HTML. PHP has built-in support for generating PDF, GIF, JPEG, and PNG images. You can also output any text, such as XHTML and XML.   
One notable feature of PHP is that it supports many databases, including MySQL, PostgreSQL, MS SQL, db2, Oracle Database, and MongoDB.    

PHP has two main applications:  
Server-side scripting – PHP is well-suited for developing dynamic websites and web applications.  
Command-line scripting – like Python and Perl, you can run PHP script from the command line to perform administrative tasks like sending emails and generating PDF files.   

How PHP works:  
First, the web browser sends an HTTP request to the web server  
Second, the PHP preprocessor locates the web server, processes PHP code to generate the HTML document.  
Third, the web server sends the HTML document back to the web browser.


## Installation
* install a web server
* install PHP
* install a database, such as MySQL   

Typically, you won’t install all this software separately because connecting them is tricky and not intended for beginners.
  
Therefore, it’s easier to find an all-in-one software package that includes PHP, a web server, and a database server. One of the most popular PHP development environments is XAMPP.  
XAMPP is an easy install Apache distribution that contains PHP, MariaDB, and Apache webserver. XAMPP supports Windows, Linux, and macOS.  
To install XAMPP on windows, you can go to the [XAMPP official website](https://www.apachefriends.org/index.html) and download the suitable version for your platform.  

## PHP Syntax
A PHP script starts with <?php and ends with ?>  
A PHP script can be placed anywhere in the document.  
PHP statements end with a semicolon (;).  
In PHP, keywords (e.g. if, else, while, echo, etc.), classes, functions, and user-defined functions are not case-sensitive. However; all variable names are case-sensitive!   

```php
<!DOCTYPE html>
<html>
<body>

<h1>My first PHP page</h1>

<?php
echo "Hello World!";
?>

</body>
</html>
```  

## PHP Comments
A comment in PHP code is a line that is not executed as a part of the program. Its only purpose is to be read by someone who is looking at the code.  
Comments can be used to:
* Let others understand your code
* Remind yourself of what you did - Comments can remind you of what you were thinking when you wrote the code
* Leave out some parts of your code  

```php
// This is a single-line comment

# This is also a single-line comment

/* This is a
multi-line comment */
```  

The multi-line comment syntax can also be used to prevent execution of parts inside a code-line:  

```php
$x = 5 /* + 15 */ + 5;
echo $x;
```  

## PHP Variables
Variables are "containers" for storing information.  
In PHP, a variable starts with the $ sign, followed by the name of the variable:  

```php
$x = 5;
$y = "John"
```  

In the example above, the variable $x will hold the value 5, and the variable $y will hold the value "John".  
When you assign a text value to a variable, put quotes around the value.   
Unlike other programming languages, PHP has no command for declaring a variable. It is created the moment you first assign a value to it.  
A variable can have a short name (like $x and $y) or a more descriptive name ($age, $carname, $total_volume).  

Rules for PHP variables:
* A variable starts with the $ sign, followed by the name of the variable
* A variable name must start with a letter or the underscore character
* A variable name cannot start with a number
* A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
* Variable names are case-sensitive ($age and $AGE are two different variables)  

The PHP echo statement is often used to output data to the screen.  

```php
$txt = "W3Schools.com";
echo "I love $txt!";

# or

echo "I love " . $txt . "!";

$x = 5;
$y = 4;
echo $x + $y;
```  

