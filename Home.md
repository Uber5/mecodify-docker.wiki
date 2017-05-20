# How to Install Mecodify Locally

This docker image was built for deployment on a server / in the cloud. It can however be used for a local installation as well. Here are the detailed steps.

## Prerequisites

* Reasonably powerful laptop or desktop computer, probably 4GB RAM minimum, and enough disk space (probably 500MB or more).
* Linux or OSX operating system.
* [docker](https://hub.docker.com/), version 1.10 or higher.
* Sufficient understanding / experience with the above is required to follow these instructions and operate Mecodify propertly. (If this is an issue, ask for help...)

## Overview

After having taken all steps below, we will be running two docker containers:

* `mecodify-mysql` runs a mysql database for us.
* `mecodify` runs the actual Mecodify service, listening on port 8090, so that we can access Mecodify via `http://localhost:8090`. The port (8090) can be adjusted to suit your environment.

It is advisable to change the passwords used in the steps below to more sophisticated ones.

## Steps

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

