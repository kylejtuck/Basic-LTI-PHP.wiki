## PHP source files
Locate the PHP source files in the src directory of this repository and extract them to a web server. The LTI class library dependency can be installed using [Composer](https://getcomposer.org/): use a command-line interface in the directory where you extracted the PHP source files and run the following command:

`composer install`

## Database tables
The table names may have a prefix (see DB_TABLENAME_PREFIX setting below). The InnoDB database engine is recommended for the tables to ensure support for the integrity constraints.

In addition, the tables used by the LTI class library are used.

**When using a MySQL or SQLite database the required database tables are created automatically when calling the Manage tool consumers page (provided the database user has the CREATE privilege).**

## Configuration
The following database configuration settings may be specified in the _config.php_ file (use the _config-dist.php_ file as a template):
* `DB_NAME` - a PDO connection string such as '''mysql:dbname=MyDb;host=localhost''' or '''sqlite:php-rating.sqlitedb'''
* `DB_USERNAME` - the database username with SELECT, INSERT, UPDATE and DELETE privileges for the database tables used by the application
* `DB_PASSWORD` - the password for the database user
* `DB_TABLENAME_PREFIX` - an optional prefix to insert before each table name

(The DB_USERNAME and DB_PASSWORD settings should be left empty for an SQLite database connection.)

## Restrict access
The admin directory is used to manage access to the application; on a production server, therefore, steps should be taken to prevent unauthorised access to this directory. For example, on an Apache web server a _.htaccess_ file with an associated user password file could be used.