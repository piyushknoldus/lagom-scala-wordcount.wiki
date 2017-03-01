**1) Download Kafka version**

kafka_2.11-0.10.0.1  [From Here](https://www.apache.org/dyn/closer.cgi?path=/kafka/0.10.0.1/kafka_2.11-0.10.0.1.tgz)

Once downloaded, you need to extract the file using this command:

tar -xzvf kafka_2.11-0.10.0.1.tgz

cd kafka_2.11-0.10.0.1/bin

**2) Start zoo keeper**

sudo ./zookeeper-server-start.sh /Path-To-Config-Folder/zookeeper.properties

**3) Start kakfa server**

sudo ./kafka-server-start.sh /Path-To-Config-Folder/server.properties

**4) To list the topic list in kafka**

sudo ./kafka-topics.sh --zookeeper  ip-address:port --list

**5) To view/consume the message in kafka**

/bin$ ./kafka-console-consumer.sh --bootstrap-server ip-address-kafka:port --zookeeper ip-address-zookeeper:port --topic wordCount --from-beginning
