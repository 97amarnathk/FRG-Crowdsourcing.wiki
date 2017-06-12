This wiki page covers the process required for restarting the Pybossa server in the event of it stopping.

> **Note:** Each step mentioned below is an independent process, hence requires 3 separate terminal windows. It is assumed that the current directory is the root folder of the PYBOSSA server. i.e If the PYBOSSA server resides as the directory "pybossa" in "Documents", you need to type the following command to change your directory. Also make sure you have activated your virtual environment ("env" if you have followed the installation guide).

```bash
# go to the PYBOSSA root folder
cd Documents/pybossa
# activate the virtual environment 'env'
source env/bin/activate
```  


### 1. Start the redis sentinel

PYBOSSA uses redis sentinel node to load balance the queries and configure the master and the slave nodes automatically. Start the sentinel with its configuration given in the file **contrib/sentinel.conf** : 

```bash
redis-server contrib/sentinel.conf --sentinel
```
This should start a non ending process, showing the following message:

```bash
15:48:42 Running RQ scheduler...
15:48:42 Checking for scheduled jobs...
15:48:42 Checking for scheduled jobs...
...

### 2. Run the scheduler and the worker

PYBOSSA uses the Python libraries RQ and RQScheduler to allow slow or computationally-heavy tasks to be run in the background in an asynchronous way. Some of the tasks are run in a periodic, scheduled, basis, like the refreshment of the cache and notifications sent to users, while others, like the sending of mails are created in real time, responding to events that may happen inside the PYBOSSA server, like sending an email with a recovery password.

To allow all this, you will need two additional Python processes to run in the background: the worker and the scheduler. The scheduler will create the periodic tasks while other tasks will be created dynamically. The worker will execute every of them.

To run the scheduler, just run the following command in a console:

```bash
rqscheduler --host IP-of-your-redis-master-node
```
> **Note:** If you have installed redis on the same server as PYBOSSA, the default IP of you redis master node should be **127.0.0.1**, so the default command should be:

```bash
rqscheduler --host 127.0.0.1
```

### 3. Run the web server

```bash
python run.py
```
 


