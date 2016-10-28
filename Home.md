### 1 Install Pre-Requisites

**Composer**
https://getcomposer.org/download/

**PHP**
http://php.net/releases/7_0_0.php

**PHP Connector for SQL Server**
https://blogs.msdn.microsoft.com/sqlphp/2016/10/10/getting-started-with-php-7-sql-server-and-azure-sql-database-on-linux-ubuntu-with-apache/

**Apache**
https://help.ubuntu.com/lts/serverguide/httpd.html

**Mcrypt and mbstring**
http://php.net/manual/en/mcrypt.setup.php

### 2 Clone the repository

Via https

    https://github.com/meet-bhagdev/todo.git

### 3 Install dependencies
On the project root there is a requirements.pip file. Make sure you install all the required dependencies before running myboard
 
    cd todo
    composer install


### 4 Syncdb

Edit your database.php with your database information

    DATABASES = {
        'default': {
             'ENGINE': 'sql_server.pyodbc',
             'NAME': 'django',
             'USER': 'sa',
             'PASSWORD': 'sqlpassdemo',
             'HOST': '10.211.55.27',
             'PORT': '1433',

             'OPTIONS': {
                  'driver': 'ODBC Driver 13 for SQL Server',
             },
         },
    }

Then run the database migration

    php artisan migrate

### 6 Run

    php artisan serve

[0]: https://github.com/henriquebastos/python-decouple