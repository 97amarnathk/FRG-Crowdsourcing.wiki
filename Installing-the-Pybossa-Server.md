

 ## 1. Setting things up

Before proceeding to install PYBOSSA you will need to configure some other applications and libraries in your system. In this page, you will get a step by step guide on how to install all the required packages and libraries for PYBOSSA using the latest Ubuntu Server Long Term Support version available at the moment:

* Ubuntu 14.04 LTS or above.



### Installing git - a distributed version control system

PYBOSSA uses the git distributed version control system for handling the PYBOSSA server source code as well as the template projects.

Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

In order to install the software, all you have to do is:

    sudo apt-get install git-core

### Installing PostgreSQL database

PostgreSQL is a powerful, open source object-relational database system. It has more than 15 years of active development and a proven architecture that has earned it a strong reputation for reliability, data integrity, and correctness.

PYBOSSA uses PostgreSQL as the main database for storing all the data, and you the required steps for installing it are the following:

    sudo apt-get install postgresql postgresql-server-dev-all libpq-dev python-psycopg2

### Installing virtualenv

To install PYBOSSA using virtualenv as it will create an isolated Python environment, helping you to manage different dependencies and versions without having to deal with root permissions in your server machine.

virtualenv creates an environment that has its own installation directories, that doesn’t share libraries with other virtualenv environments (and optionally doesn’t access the globally installed libraries either).

You can install the software if you want at the system level if you have root privileges, however this may lead to broken dependencies in the OS for all your Python packages, so if possible, avoid this solution and use the virtualenv solution.

Installing virtualenv in the Ubuntu server could be done like this:

   sudo apt-get install python-virtualenv

### Installing the PYBOSSA Python requirements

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

Create a settings file and enter your SQLAlchemy DB URI (you can also override default settings as needed):

    cp settings_local.py.tmpl settings_local.py
    # now edit ...
    vim settings_local.py

Create the alembic config file and set the sqlalchemy.url to point to your database:

    cp alembic.ini.template alembic.ini
    # now set the sqlalchemy.url ...

### Installing Redis

Since version v0.2.1, PYBOSSA uses Redis not only for caching objects and speed up the site, but also for limiting the usage of the API requests.

Latest Redis can be installed by downloading the package directly from its official Redis site. Since Ubuntu 14.04 you can also use the internal package:

    sudo apt-get install redis-server

Once you have downloaded it, and installed it, you will need to run two instances:
* Lorem Ipsum Dolores



