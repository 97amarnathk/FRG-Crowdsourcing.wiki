
This wiki page contains a step by step guide to install the Pybossa server. Further details can be found [here](http://docs.pybossa.com/en/latest/install.html)

# Contents
1. [Setting things up](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#1-setting-things-up)
    * [Installing git](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#installing-git---a-distributed-version-control-system)
    * [Installing PostgreSQL](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#installing-postgresql-database)
    * [Installing virtualenv](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#installing-virtualenv)
    * [Installing Redis](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#installing-redis)

2. [Speeding up the site](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#2-speeding-up-the-site)
3. [Configuring the database](https://github.com/97amarnathk/FRG-Crowdsourcing/wiki/Installing-the-Pybossa-Server#3-configuring-your-database)

### Requirements Recommended
* Ubuntu 14.04 LTS or above
* Python 2.7.6 or above
* PostgreSQL 9.3 or above
* Redis 2.6 or above
* pip 6.1 or above

## 1. Setting things up

Before proceeding to install PYBOSSA you will need to configure some other applications and libraries in your system. In this page, you will get a step by step guide on how to install all the required packages and libraries for PYBOSSA using the latest Ubuntu Server Long Term Support version available at the moment:

* Ubuntu 14.04 LTS or above.



### Installing git - a distributed version control system

PYBOSSA uses the git distributed version control system for handling the PYBOSSA server source code as well as the template projects.

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

In order to install the software, all you have to do is:

```bash    
sudo apt-get install git-core
```

### Installing PostgreSQL database

PostgreSQL is a powerful, open source object-relational database system. It has more than 15 years of active development and a proven architecture that has earned it a strong reputation for reliability, data integrity, and correctness.

PYBOSSA uses PostgreSQL as the main database for storing all the data, and you the required steps for installing it are the following:

```bash
sudo apt-get install postgresql postgresql-server-dev-all libpq-dev python-psycopg2
```

### Installing virtualenv

To install PYBOSSA using virtualenv as it will create an isolated Python environment, helping you to manage different dependencies and versions without having to deal with root permissions in your server machine.

virtualenv creates an environment that has its own installation directories, that doesn’t share libraries with other virtualenv environments (and optionally doesn’t access the globally installed libraries either).

You can install the software if you want at the system level if you have root privileges, however this may lead to broken dependencies in the OS for all your Python packages, so if possible, avoid this solution and use the virtualenv solution.

Installing virtualenv in the Ubuntu server could be done like this:

```bash
sudo apt-get install python-virtualenv
```

### Installing the PYBOSSA Python requirements

```bash
# get the source code
git clone --recursive https://github.com/Scifabric/pybossa
# Access the source code folder
cd pybossa
virtualenv env
# Activate the virtual environment
source env/bin/activate
# Upgrade pip to latest version
pip install -U pip
# Install the required libraries
pip install -r requirements.txt
```

Create a settings file and enter your SQLAlchemy DB URI (you can also override default settings as needed):

```bash
cp settings_local.py.tmpl settings_local.py
# now edit ...
vim settings_local.py
```

Create the alembic config file and set the sqlalchemy.url to point to your database:

```bash
cp alembic.ini.template alembic.ini
# now set the sqlalchemy.url ...
```

### Installing Redis

Since version v0.2.1, PYBOSSA uses Redis not only for caching objects and speed up the site, but also for limiting the usage of the API requests.

Latest Redis can be installed by downloading the package directly from its official Redis site. Since Ubuntu 14.04 you can also use the internal package:

```bash
sudo apt-get install redis-server
```

Once you have downloaded it, and installed it, you will need to run two instances:
* Redis-sever: as a master node, accepting read and write operations.
* Redis-sentinel: as a sentinel node, to configure the master and slave Redis nodes.

Redis can be run in sentinel mode with the –sentinel arg, or by its own command named: redis-sentinel. This will vary from your distribution and version of Redis, so check its help page to know how you can run it.

In any case, you will need to run a sentinel node, as PYBOSSA uses it to load-balance the queries, and also to autoconfigure the master and slaves automagically.

In order to run PYBOSSA, you will need first to configure a Sentinel node. Create a config file named sentinel.conf with something like this:

```bash
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 60000
sentinel failover-timeout mymaster 180000
sentinel parallel-syncs mymaster 1
```

In the contrib folder you will find a file named sentinel.conf that should be enough to run the sentinel node. Thus, for running it:

```bash
redis-server contrib/sentinel.conf --sentinel
```

## 2. Speeding up the site

PYBOSSA comes with a Cache system that it is enabled by default. PYBOSSA uses a Redis server to cache some objects like projects, statistics, etc. The system uses the Sentinel feature of Redis, so you can have several master/slave nodes configured with Sentinel, and your PYBOSSA server will use them “automagically”.

Once you have started your master Redis-server to accept connections, Sentinel will manage it and its slaves. If you add a slave, Sentinel will find it and start using it for load-balancing queries in PYBOSSA Cache system.

For more details about Redis and Sentinel, please, read the official documentation.

If you want to disable it, you can do it with an environment variable:

    export PYBOSSA_REDIS_CACHE_DISABLED='1'

PYBOSSA uses the Python libraries RQ and RQScheduler to allow slow or computationally-heavy tasks to be run in the background in an asynchronous way.

Some of the tasks are run in a periodic, scheduled, basis, like the refreshment of the cache and notifications sent to users, while others, like the sending of mails are created in real time, responding to events that may happen inside the PYBOSSA server, like sending an email with a recovery password.

To allow all this, you will need two additional Python processes to run in the background: the worker and the scheduler. The scheduler will create the periodic tasks while other tasks will be created dynamically. The worker will execute every of them.

To run the scheduler, just run the following command in a console:

```bash
rqscheduler --host IP-of-your-redis-master-node
```bash

Similarly, to get the tasks done by the worker, run:

```bash
python app_context_rqworker.py scheduled_jobs super high medium low email maintenance
````

It is also recommended the use of supervisor for running these processes in an easier way and with a single command.

## 3. Configuring your Database

You need first to add a user to your PostgreSQL DB:

```bash
sudo su postgres
createuser -d -P pybossa
```

Use password:
    
    tester

when prompted

After running the last command, you maybe also have to answer to these questions:

* Shall the new role be a super user? Answer n (press the n key).
* Shall the new role be allowed to create databases? Answer y (press the y key).
* Shall the new role be allowed to create more new roles? Answer n (press the n key).

And now, you can create the database:

```bash
createdb pybossa -O pybossa
```

Finally, exit the postgresql user:

```bash
exit
```

Then, populate the database with its tables:

```bash
python cli.py db_create
```

Run the web server:

```bash
python run.py
```

Open in your web browser the following URL:

    http://localhost:5000

And if you see the following home page, then, your installation has been completed:

![](http://i.imgur.com/DGfw5mI.png?1)