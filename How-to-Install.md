# How to Install Mecodify via Docker

This docker image was built for deployment on a server / in the cloud. It can however be used for a local test setup as well. Here are the detailed steps.

## Prerequisites

* Reasonably powerful laptop or desktop computer, probably 8GB RAM minimum, and enough disk space (probably 2GB or more).
* Linux or OSX operating system.
* [docker](https://hub.docker.com/), version 1.10 or higher.
* Sufficient understanding / experience with the above is required to follow these instructions and operate Mecodify properly. (If this is an issue, ask for help...)

## Overview

After having taken all steps below, we will be running two docker containers:

* `mecodify-mysql` runs a mysql database for us.
* `mecodify` runs the actual Mecodify service, listening on port 8090, so that we can access Mecodify via `http://localhost:8090`. The port (8090) can be adjusted to suit your environment.

Tips:

* If you want to use a pre existing MySQL, then installation becomes easier: You don't need
  the "data" directory, and can skip the first "docker run" command. Just use your own database details
  in `configurations.php`.
* It is advisable to change the passwords used in the steps below to more sophisticated ones.

## Screencast

[![asciicast](https://asciinema.org/a/c91q36qcjozk1kgxos0sunbs2.png)](https://asciinema.org/a/c91q36qcjozk1kgxos0sunbs2)

## Steps

### Setup Directories and the Configuration File

Create a directory to keep configuration and database files:

```
mkdir mecodify-files
cd mecodify-files
```

Inside this new directory, create another directory for database files:

```
mkdir data
```

Pull the configuration file:

```
curl -L https://rawgit.com/wsaqaf/mecodify/master/configurations_empty.php -o configurations.php
```

Change at least the following values in `configurations.php` like this:

```
$website_url="http://localhost:8090";
$website_title="My Mecodify";
$mysql_db="mecodify";
$mysql_server = "mysql";
$mysql_pw = "secret";
```

### Create Containers

First, start the database container:

```
docker run -d \
  -e MYSQL_ROOT_PASSWORD=secret \
  -v /Users/chris/mecodify-files/data:/var/lib/mysql \
  --name mecodify-mysql \
  mysql:5
```

Note: Replace `/Users/chris/` with the absolute path where you created the `mecodify-files` folder.

Once running, create the database and grant access to a `mecodify` user:

```
docker exec -it mecodify-mysql \
  mysql -u root -p -e "create database mecodify;"
docker exec -it mecodify-mysql \
  mysql -u root -p -e "grant all on *.* to 'mecodify'@'%' identified by 'secret';"
```

Note: When prompted, enter the Mysql root password (`secret` in these instructions).

Next, start the Mecodify container:

```
docker run -d -p 8090:80 \
  -v /Users/chris/mecodify-files/configurations.php:/var/www/html/configurations.php \
  --link mecodify-mysql:mysql \
  --name mecodify \
  chris5/mecodify-docker:latest
```

Again, replace `/Users/chris/` with the absolute path where you created the `mecodify-files` folder

### Use Mecodify

Access `http://localhost:8090`, you should see the Mecodify app.

Now follow [the Mecodify user manual](https://github.com/wsaqaf/mecodify/blob/master/manual.md).
