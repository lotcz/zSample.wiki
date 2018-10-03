## Prerequisites

See [zEngine wiki](https://github.com/lotcz/zEngine/wiki) for prerequisites.

## Installation

### Download

First step is to fetch latest app source codes directly from GitHub:

    cd /var/www
    git clone --depth 1 -b v2 --single-branch https://github.com/lotcz/zSample.git zSample

### Install zEngine

Now we have the app, it can download zEngine automatically:

    cd zSample
    make install_files

This also prepared all config files and put zSample.conf into apache's sites and enabled it.

### Configure

Now we need to configure our application.

Edit `/etc/apache2/sites-available/zSample.conf` to configure apache website.

    nano /etc/apache2/sites-available/zSample.conf

Edit `app/config/db.php` to set up db connection.

    nano app/config/db.php

You must have working database connection before next step. Make sure that catalog is created and accessible by user that you put into config file.

You will still want to make few changes in configuration:

- edit `app/config/core.php` to change base site URL and make sure debug mode is off
- edit `app/config/emails.php` to set up actual email your site will use when sending emails
- edit `app/config/errorlog.php` to set up real path for error log file
- edit `app/config/jobs.php` to set up secure security token

### Initialize

Run init script to initialize database:

    make install_db root_name=root root_pass=password db_name=database

All parameters are optional. If you don't provide root login and password, credentials from `app/config/db.php` will be used.

Last, you will probably want to create some intial admin user so you can log into the application:

    make adduser admin_name="Karel Zavadil" admin_login=karel admin_email=admin@test.com admin_password=password

Now you have working application.

## Update

Update within same major version:

    cd /var/www/zSample
    make update
