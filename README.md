# Databricks_2026_Mon_950

# Local Spark setup

## pyspark

Unzip Spark into a folder which we will call SPARK_HOME.

```
cd $SPARK_HOME/bin
./pyspark
```

## Spark Cluster

```
cd $SPARK_HOME/sbin
./start-master.sh
```
This will report the URL of the master node, e.g. `spark://<hostname>:7077`. You can use this URL to connect to the cluster from your code.
```

On the same machine or another machine, you can start a worker node with the following command:
```
cd $SPARK_HOME/sbin
./start-worker.sh spark://<hostname>:7077
```
To connect to the cluster from pyspark use:
```
sc.stop()
sc = SparkContext('spark://<hostname>:7077')
```
before running any Spark code.