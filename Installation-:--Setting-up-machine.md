### Setting up host for Kafka and related software installation
I am using Oracle Linux 7.2 for this project.

I will be using a dedicated user 'dataagg' for all software installation.

Following directory structure will be used for software installation.

| Directory | Description | Software version |
|---|---|---|
| /opt/software | Temp directory for software binaries | N/A |
| /opt/kafka | Confluent Kafka installation | 4.1 |
| /opt/flume | Apache Flume installation | TBD |
| /opt/hadoop | Core hadoop installation | TBD |
| /opt/spark | Apache Spark installation | TBD |
| /opt/data-aggregrator | Code for this project | |

Following directory structure will be used for storing data

| Directory | Description |
|---|---|
| /data/kafka | Kafka logs, checkpoint and zookeeper files|
| /data/hadoop | Data written to HDFS |
| /data/localfs | Data written to local file system|

