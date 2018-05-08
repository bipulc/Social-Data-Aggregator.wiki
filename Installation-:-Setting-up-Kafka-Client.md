#### Install Confluent Kafka python client On OL7

OL 7.2 comes with Python 2.7.5, but in case you need to install it or upgrade it Daniel Eriksson's has written an excellent blog on installing latest version Python is great resource for this purpose.
https://danieleriksson.net/2017/02/08/how-to-install-latest-python-on-centos/ on this topic.

Install required packages and confluent-kafka client package.
Enable EPEL repository in /etc/yum.repos.d/public-yum-ol7.repo file to get librdkafka-devel package.
```
sudo yum install gcc
sudo yum install librdkafka-devel
sudo yum install python-devel
pip install confluent-kafka
```