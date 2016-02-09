# Seismic Project

Before building the project make sure you have Apache Maven installed. You have to have Apache Kafka (at least version 0.9) installed on your system. Also, make sure that you build the project in Java 8 environment. 
***


#### [Start Zookeeper and Kafka servers](https://github.com/agolotin/SeismicProject/wiki/Kafka-settings)

In the future the process will be automated, but as of now, follow the instructions below
* Start the Zookeeper server: `zookeeper-server-start.sh /usr/local/etc/kafka/zookeeper.properties`
* Start Kafka server: `kafka-server-start.sh /usr/local/etc/kafka/server.properties`
* Create a new topic `kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test`