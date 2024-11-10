Welcome to the kafkaServer wiki!

Scripts to run the project:
```
zookeeper-server-start kafka_2.13-3.9.0/config/zookeeper.properties
kafka-server-start kafka_2.13-3.9.0/config/server.properties
```

Optional: create a topic
```
kafka-topics --create --topic testing_data --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

```
python producer.py
python consumer.py
```

Run tests (uncomment the last line)
```
python unit_tests/test_forest_random_points.py
```
