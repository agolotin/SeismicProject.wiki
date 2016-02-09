

In the future the process will be automated, but as of now, follow the instructions below
1. Start the Zookeeper server: `zookeeper-server-start.sh /usr/local/etc/kafka/zookeeper.properties`
2. Start Kafka server: `kafka-server-start.sh /usr/local/etc/kafka/server.properties`
3. Create a new topic `kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test`  
* fdgsdfg