Producer config like this

```xml
<!-- Message Producer -->
<bean id="messageProducer" class="org.darkphoenixs.compatible.MQProducerDemo">
        <property name="topic" value="TOPIC_NAME"/>
        <property name="messageEncoder" ref="messageEncoder"/>
        <property name="activemqTemplate" ref="activemqTemplate"/>
        <property name="activemqDestination" ref="activemqDestination"/>
        <property name="rocketmqDefaultProducer" ref="rocketmqDefaultProducer"/>
        <property name="rocketmqTransactionProducer" ref="rocketmqTransactionProducer"/>
        <property name="kafkaMessageSenderPool" ref="kafkaMessageSenderPool"/>
        <property name="type" value="KAFKA or ACTIVEMQ or ROCKETMQ"/>
</bean>
```

`messageEncoder`        : implements org.darkphoenixs.mq.codec.MQMessageEncoder.

`kafkaMessageSenderPool`: implements org.darkphoenixs.kafka.pool.MessageSenderPool.

`activemqTemplate`   : org.springframework.jms.core.JmsTemplate.

`activemqDestination`: ActiveMQTopic or ActiveMQQueue.

`rocketmqDefaultProducer`    : org.apache.rocketmq.client.producer.DefaultMQProducer.

`rocketmqTransactionProducer`: org.apache.rocketmq.client.producer.TransactionMQProducer.

`topic` : Topic name.

`type`  : KAFKA or ACTIVEMQ or ROCKETMQ.

**Note**: `type` must be last set !

_Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._