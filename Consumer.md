**Consumer UML Design**

![image](http://darkphoenixs.org/message-queue-client-framework/uml/consumer.png)

ActiveMQ Consumer config like this

```xml
<!-- ActiveMQ Message Consumer -->
<bean id="messageConsumer" class="org.darkphoenixs.activemq.consumer.MessageConsumer">
</bean>
```

Kafka Consumer config like this

```xml
<!-- Kafka Message Consumer -->
<bean id="messageConsumer" class="org.darkphoenixs.kafka.consumer.MessageConsumer">
</bean>
```

RocketMQ Consumer config like this

```xml
<!-- RocketMQ Message Consumer -->
<bean id="messageConsumer" class="org.darkphoenixs.rocketmq.consumer.MessageConsumer">
</bean>
```

_The config is consumer examples above, You can extends `AbstractConsumer` to program your consumer. Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._