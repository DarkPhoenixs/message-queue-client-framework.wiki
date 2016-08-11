If you want to use the kafka new consumer api [KafkaConsumer](http://kafka.apache.org/090/javadoc/index.html?org/apache/kafka/clients/consumer/KafkaConsumer.html), config like this

```xml
<!-- Kafka New Receiver Pool -->
<bean id="messageReceiverPool" class="org.darkphoenixs.kafka.pool.KafkaMessageNewReceiverPool"
      init-method="init" destroy-method="destroy">
    <property name="messageAdapter" ref="messageAdapter"/>
    <property name="config" value="kafka/newconsumer.properties"/>
    <property name="poolSize" value="10"/>
</bean>
```
Note: init-method and destroy-method are required.