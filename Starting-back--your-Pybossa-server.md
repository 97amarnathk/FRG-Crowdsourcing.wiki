This wiki page covers the process required for restarting the Pybossa server in the event of it stopping.

### 1. Start the redis sentinel

PYBOSSA uses redis sentinel node to load balance the queries and configure the master and the slave nodes automatically. Start the sentinel with its configuration given in the file **contrib/sentinel.conf** : 

```bash
redis-server contrib/sentinel.conf --sentinel
```
