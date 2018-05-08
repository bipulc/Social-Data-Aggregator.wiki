### Setting up host for Kafka and related software installation

I will be using a dedicated user 'dataagg' for all software installation.
Following directory structure will be used for software installation.

| Directory | Description |
|---|---|
| /opt/software | Temp directory for software binaries |
| /opt/kafka | Confluent Kafka installation |
| /opt/flume | Apache Flume installation |
| /opt/hadoop | Core hadoop installation |
| /opt/spark | Apache Spark installation |
| /opt/data-aggregrator | Code for this project |

Following directory structure will be used for storing data

| Directory | Description |
|---|---|
| /data/kafka | Kafka logs, checkpoint and zookeeper files|
| /data/hadoop | Data written to HDFS |
| /data/localfs | Data written to local file system|


Software version

Kafka - 4.1 
Hadoop 
Flume
Hive *
HBase *
Spark