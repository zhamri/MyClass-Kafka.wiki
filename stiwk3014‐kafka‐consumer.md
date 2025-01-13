## Docker compose file
```yml
version: '3.8'
services:
  kafka-consumer:
    image: zhamri/stiwk3014-kafka-consumer:latest
    container_name: kafka_consumer_service
    ports:
      - "${SERVER_PORT:-5152}:${SERVER_PORT:-5152}"
    environment:
      - SERVER_PORT=5152
      - KAFKA_BOOTSTRAP_SERVERS=100.50.200.200:9092
      - CONSUMER_GROUP_ID=stiwk3014-group1
      - CONSUMER_AUTO_OFFSET_RESET=earliest
      - KAFKA_TOPIC=stiwk3014-topic
```

## Open browser
```
http://localhost:5152/
```

## Open Terminal
```
docker exec -it kafka kafka-console-consumer.sh \
  --bootstrap-server 100.50.200.200:9092 \
  --topic stiwk3014-topic \
  --group stiwk3014-group1 \
  --from-beginning
```