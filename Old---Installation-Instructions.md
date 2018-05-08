### Confluent Kafka 3.3.1 and Kafka Python Client Installation on a Single Node VM

I am using a Virtual Machine running Centos 7 on Oracle Cloud. However, the following installation procedure will work on Centos 6 or 7 running on local machine or any Cloud.

#### Software

Following software are prerequisite for Confluent Kafka. I have used Open Source confluent Kafka version 3.3.1 for my development. 

_To do - upgrade to Kafka 4.0_

I have used Python to develop the data collection and writer code and thats the reason for using Confluent Kafka and not Apache Kafka. Confluent Kafka supports API in many other programming language including Python.

* Java - jdk-8u151-linux-x64.rpm
* Confluent Kafka - confluent-oss-3.3.1-2.11.tar.gz
* Confluent Kafka Python client
* Code from Social-Data-Aggregator (this) repository

#### Directory structure

Software and code are installed in the following directory structure on VM.

* /kafka  - For Kafka log file
* /bdsw   - For software installation
* /data   - To write Twitter events from kafka to local Filesystem or HDFS
* /bdsw/Social-Data-Aggregator-master - For dataCollection and dataWriter code

#### Install Oracle Java

Copy Java software files to /bdsw and run

`sudo rpm -Uvh /bdsw/jdk-8u151-linux-x64.rpm`

#### Install Confluent Kafka 3.3.1

Copy Confluent Kafka software file to /bdsw directory and run

```
gunzip confluent-oss-3.3.1-2.11.tar.gz
tar xvf confluent-oss-3.3.1-2.11.tar.gz
```

#### Add hostname to /etc/hosts

Kafka process needs to resolve hostname from IP addresses. On one occasion, kafka process failed to start due to missing hostname from /etc/hosts file and as a resolution / workaround add hostname to /etc/hosts file.

#### Start Confluent Kafka

Navigate to /bdsw/confluent-3.3.1/bin and run
```
./confluent start

[ravello@k-node1 bin]$ ./confluent start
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
```

#### Check Status

```
[ravello@k-node1 bin]$ ./confluent status
connect is [UP]
kafka-rest is [UP]
schema-registry is [UP]
kafka is [UP]
zookeeper is [UP]
```

#### Change location of log directory

By default, the Confluent Kafka writes data to /tmp directory

```
-rw-rw-r--. 1 ravello ravello   24 Jan 10 16:45 confluent.current
drwx------. 7 ravello ravello 4096 Jan 10 16:46 confluent.S9PSJvdk
```

And pointer to actual location of Kafka logs and other associated artifacts is in file /tmp/confluent.current.

In order to write Kafka topic data to location other than /tmp, 

modify server.properties file in /bdsw/confluent-3.3.1/etc/kafka directory.

```
Uncomment 
#delete.topic.enable=true  to allow deletion of topic

#A comma seperated list of directories under which to store log files
#log.dirs=/tmp/kafka-logs
log.dirs=/kafka/data

modify zookeeper.properties file

#the directory where the snapshot is stored.
#dataDir=/tmp/zookeeper
dataDir=/kafka/zookeeper

also set the following environment variable
CONFLUENT_CURRENT=/kafka/data
```

and restart confluent

#### Install Confluent Kafka python client On Centos 6

Install Python 2.7. Daniel Eriksson's blog on installing latest version Python is great resource for this purpose.
https://danieleriksson.net/2017/02/08/how-to-install-latest-python-on-centos/

Install other required packages
```
sudo yum install gcc
```
For Centos 6, enable REMI repo for librdkafka-devel.
```
sudo wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
sudo rpm -Uvh remi-release-6.rpm
sudo yum --enablerepo=remi install librdkafka-devel
sudo pip27 install confluent-kafka
```

#### Install Confluent Kafka python client On Centos 7

Install Python 2.7. Daniel Eriksson's blog on installing latest version Python is great resource for this purpose.
https://danieleriksson.net/2017/02/08/how-to-install-latest-python-on-centos/

Install other required packages
```
sudo yum install gcc
sudo yum install librdkafka-devel
sudo yum install python-devel
pip install confluent-kafka
```
#### Install tweepy Python Package

In the dataCollection and dataWriter script, I make use of tweepy package to collect data from Twitter.
```
pip install tweepy
```

#### Install Data-Aggregator scripts

Download code from github using “clone or download -> download zip” and transfer the archive Social-Data-Aggregator-master.zip to the target host. Unzip the archive and you will have the following directory and files.

```
Social-Data-Aggregator-master/
├── DataCollection_twitter_fb.jpg
├── README.md
bin
├── dataCollection.ksh
├── dataCollection.py
├── dataWriter.ksh
├── dataWriter.py
├── libdataCollection.py
└── libdataWriter.py
├── etc
│   └── configfile
└── logical_architecture.jpg
```

Before using the dataCollection or dataWriter code, you need to review and modify configfile. All the attributes in the configfile have comments associated with them. Change the location to write log file, out put files and also the tokens to collect.

#### Create Kafka Topic

Before start collecting data, create the kafka topic. I am using a topic with 2 partitions (as I will have 2 consumers). Replication factor is 1 as it is a single broker installation.

Navigate to /bdsw/confluent-3.3.1 /bin and execute

```
./kafka-topics --zookeeper localhost:2181 --create --topic twitter_raw_data --replication-factor 1 --partitions 2
And check the topic using 
./kafka-topics --zookeeper localhost:2181 --list
```

#### Collect Twitter Data

Navigate to Social-Data-Aggregator-master/bin and run
```
./dataCollection.py -c ../etc/configfile -s twitter
```

#### Write Data to local FS

Navigate to Social-Data-Aggregator-master/bin
```
./dataWriter.py -c ../etc/configfile
```
dataWriter.py script reads data from Kafka topic and write to local file system (or HDFS depending on configuration setting). The location of output files are defined in the configuration file.

***
