**Producer UML Design**

![image](http://darkphoenixs.org/message-queue-client-framework/uml/producer.png)

ActiveMQ Producer config like this

```xml
<!-- ActiveMQ Message Producer -->
<bean id="messageProducer" class="org.darkphoenixs.activemq.producer.MessageProducer">
	<property name="jmsTemplate" ref="jmsTemplate" />
	<property name="destination" ref="sendDestination" />
</bean>
```

Kafka Producer config like this

```xml
<!-- Kafka Message Producer -->
<bean id="messageProducer" class="org.darkphoenixs.kafka.producer.MessageProducer">
	<property name="messageTemplate" ref="messageTemplate" />
	<property name="destination" ref="destination" />
</bean>
```

RocketMQ Producer config like this

```xml
<!-- RocketMQ Message Producer -->
<bean id="messageTemplate" class="org.darkphoenixs.rocketmq.producer.MessageProducer">
        <property name="topic" value="QUEUE_TEST"/>
        <property name="messageEncoder" ref="messageEncoder"/>
        <property name="defaultMQProducer" ref="defaultMQProducer"/>
</bean>
```

_Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._