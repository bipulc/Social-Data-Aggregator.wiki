### Confluent Kafka 4.1 Installation on a Single Node VM

I am using a Virtual Machine running Oracle Linux Server release 7.2 on Oracle Cloud. However, the following installation procedure will work on OL6, Centos 6 or 7 running on local machine or any Cloud.

#### Software

Following software are prerequisite for Confluent Kafka. I have used Open Source confluent Kafka version 4.1 for my development. 

I have used Python to develop the data collection and writer code and thats the reason for using Confluent Kafka and not Apache Kafka. Confluent Kafka supports API in many other programming language including Python.

* Java - jdk-8u171-linux-x64.rpm
* confluent-oss-4.1.0-2.11.tar.gz

#### Directory structure

Software and code are installed in the following directory structure on VM.

* /opt/kafka   - For Kafka software installation
* /data/kafka   - For Kafka log file


#### Install Oracle Java

Copy Java software files to /bdsw and run

`sudo rpm -Uvh /opt/software/jdk-8u171-linux-x64.rpm`

#### Install Confluent Kafka 3.3.1

Copy Confluent Kafka software file to /bdsw directory and run

```
gunzip confluent-oss-4.1.0-2.11.tar.gz
tar xvf confluent-oss-4.1.0-2.11.tar
```

#### Add hostname to /etc/hosts

Kafka process needs to resolve hostname from IP addresses. On one occasion, kafka process failed to start due to missing hostname from /etc/hosts file and as a resolution / workaround add hostname to /etc/hosts file.

#### Start Confluent Kafka

Navigate to /opt/kafka/confluent-4.1.0/bin and run
```
./confluent start

Using CONFLUENT_CURRENT: /tmp/confluent.ctpRZMcs
Starting zookeeper
zookeeper is [UP]
Starting kafka
kafka is [UP]
Starting schema-registry
schema-registry is [UP]
Starting kafka-rest
kafka-rest is [UP]
Starting connect
connect is [UP]
Starting ksql-server
ksql-server is [UP]

```

#### Check Status

```
[dataagg@dataagg-01 ~]$ confluent status
ksql-server is [UP]
connect is [UP]
kafka-rest is [UP]
schema-registry is [UP]
kafka is [UP]
zookeeper is [UP]
[dataagg@dataagg-01 ~]$ 
```

#### Change location of log directory

By default, the Confluent Kafka writes data to /tmp directory

```
-rw-rw-r--. 1 ravello ravello   24 Jan 10 16:45 confluent.current
drwx------. 7 ravello ravello 4096 Jan 10 16:46 confluent.S9PSJvdk
```

And pointer to actual location of Kafka logs and other associated artifacts is in file /tmp/confluent.current.

In order to write Kafka topic data to location other than /tmp, 

modify server.properties file in /opt/kafka/confluent-4.1.0/etc/kafka directory.

```
Uncomment 
#delete.topic.enable=true  to allow deletion of topic

#A comma seperated list of directories under which to store log files
#log.dirs=/tmp/kafka-logs
log.dirs=/data/kafka

modify zookeeper.properties file

#the directory where the snapshot is stored.
#dataDir=/tmp/zookeeper
dataDir=/data/zookeeper

also set the following environment variable
CONFLUENT_CURRENT=/data/kafka
```

and restart confluent