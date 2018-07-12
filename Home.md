## Prerequisites

See [zEngine wiki](https://github.com/lotcz/zEngine/wiki) for prerequisites.

## Install

### Download

First step is to fetch latest app source codes directly from GitHub:

    cd /var/www
    git clone --depth 1 -b v2 --single-branch https://github.com/lotcz/zSample.git zSample

### Install zEngine

Now we have the app, it can download zEngine automatically:

    cd zSample
    make install

This also prepared all config files.

### Configure

Now we need to configure our application.

Edit `app/config/mysql.php` and set up db connection.

    nano app/config/mysql.php

You must have working database connection before next step. Make sure that catalog is created and accessible by user that you put into config file.

### Initialize

Run init script to initialize database:

    make init root_name=root root_pass=password

## Update

Update within same major version:

    cd /var/www/zSample
    make update
