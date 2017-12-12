**Listener UML Design**

![image](http://darkphoenixs.org/message-queue-client-framework/uml/listener.png)

ActiveMQ Consumer Listener config like this

```xml
<!-- ActiveMQ Consumer Listener -->
<bean id="consumerListener" class="org.darkphoenixs.activemq.listener.MessageConsumerListener">
	<property name="consumer" ref="messageConsumer" />
</bean>
```

Kafka Consumer Listener config like this

```xml
<!-- Kafka Consumer Listener -->
<bean id="consumerListener" class="org.darkphoenixs.kafka.listener.KafkaMessageConsumerListener">
	<property name="consumer" ref="messageConsumer" />
</bean>
```

RocketMQ Consumer Listener config like this

```xml
<!-- RocketMQ Consumer Listener -->
<bean id="consumerListener" class="org.darkphoenixs.rocketmq.listener.RocketmqMessageConsumerListener">
	<property name="consumer" ref="messageConsumer" />
</bean>
```

_Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._