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

    'sqlsrv' => [
			'driver'   => 'sqlsrv',
			'host'     => '10.211.55.27',
			'database' => env('DB_DATABASE', 'laravel'),
			'username' => env('DB_USERNAME', 'sa'),
			'password' => env('DB_PASSWORD', 'sqlpassdemo'),
			'prefix'   => '',
		],

Then run the database migration

    php artisan migrate
    chmod 777 -R storage

### 5 Run

    php artisan serve

[0]: https://github.com/henriquebastos/python-decouple