## Step 1: mod_rewrite

Make sure mod_rewrite is loaded and running. For MAMP, check /Applications/MAMP/conf/apache/httpd.conf to make sure that it contains the following line and that it's not commented out:  

    LoadModule rewrite_module modules/mod_rewrite.so

(This should be the default in current versions of MAMP.)

## Step 2: MAMP

Run MAMP and fire up PHPMyAdmin in your browser (e.g., http://localhost:8888/phpMyAdmin)

## Step 3: Database

Create a database for JS Bin (e.g., "jsbin") and create a user (e.g., "jsbin-user") and give the full access to the database. (Note: use more restricted access for deployment environments – these instructions are for trusted contexts)

Use the SQL tab to run the SQL in the following file:

    <your-jsbin-folder>/build/jsbin.sql

(This will create the tables that JS Bin needs to save data locally.)

## Step 4 config.php

### 4.1 Database details

In <your-jsbin-folder>/config.php, add your database name, database user, database password, and database host. e.g., 

    define('DB_NAME', 'jsbin');
    define('DB_USER', 'jsbin-user');  
    define('DB_PASSWORD', 'password'); 
    define('DB_HOST', 'localhost');

### 4.2 Offline for debug or not

Update the offline detection to work on your Mac. e.g., 

    define('OFFLINE', is_dir('/Users/'));
    
You can manually set this to `true` or `false`. By setting `OFFLINE` to true, the main jsbin.js script will be built on the fly on every request (which is fine for an offline enviroment).

### 4.3 Host url

Change the HOST definition in <your-jsbin-folder>/config.php to point to your local server. e.g., 

    define('HOST', 'http://localhost:8888');
    
If your version of JS Bin runs from a subdirectory, like http://localhost:8888/jsbin/ you need to set a root:

    define('ROOT', '/<your-jsbin-folder>/');
    
(Note that the trailing slash is important.)

**Important for subdirectory hosting:** If you are running in a subdirectory, you must also change the `.htaccess` file. Change the `RewriteBase` to include:

    RewriteBase /<your-jsbin-folder>/

You also have to change the ajax url in js/chrome/beta.js from '/sethome' to '/<your-jsbin-folder>/sethome'. Otherwise, jsbin.home('user', 'password') will not work.

### 4.4 Online environment
If you install jsbin not only on your localhost, you should look for the correct path to your folder on the server, not in the browser-adress. You can change the OFFLINE-rule from above accordingly:

    define('ONLINE', is_dir('/path/to/your/website/jsbin/')); 

## Step 5 (optional) Build

If you are not running in `OFFLINE` mode, and you want to use a pre-built jsbin.js file, you need to build the script for first time use (and re-build if any subsequent changes are made):

    make

## Step 6 Have fun!

That should be it!  If you have any trouble with this process, drop me a [bug report](http://github.com/remy/jsbin/issues) and we'll update this documentation to help others.

Cheers,

\- @rem