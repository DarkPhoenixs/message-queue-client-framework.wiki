If you want to use the kafka new producer api [`KafkaProducer`](http://kafka.apache.org/090/javadoc/index.html?org/apache/kafka/clients/producer/KafkaProducer.html), config like this

```xml
<!-- Kafka New Sender Pool -->
<bean id="messageSenderPool" class="org.darkphoenixs.kafka.pool.KafkaMessageNewSenderPool" 
      init-method="init" destroy-method="destroy">
    <property name="poolSize" value="10"/>
    <property name="config" value="kafka/newproducer.properties"/>
</bean>
```
**Note**: `init-method` and `destroy-method` are required.
