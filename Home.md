## Install

### Download

    cd /var/www
    git clone --depth 1 -b v2 --single-branch https://github.com/lotcz/zSample.git zSample
    cd zSample
    make install

### Configure

Edit `app/config/mysql.php` and set up db connection.

    nano app/config/mysql.php

You must have working database connection before next step.

### Initialize

Run init script to initialize database:

    make init root_name=root root_pass=password

## Update

Update within same major version:

    cd /var/www/zSample
    make update
