ActiveMQ Consumer Listener config like this

```xml
    <!-- ActiveMQ Consumer Listener -->
    <bean id="consumerListener" class="org.darkphoenixs.mq.listener.MQMessageListenerAdapter">
        <property name="consumerAdapter" ref="messageConsumer"/>
        <property name="type" value="ACTIVEMQ"/>
    </bean>
```

Kafka Consumer Listener config like this

```xml
    <!-- Kafka Consumer Listener -->
    <bean id="messageListener" class="org.darkphoenixs.mq.listener.MQMessageListenerAdapter">
        <property name="consumerAdapter" ref="messageConsumer"/>
        <property name="messageDecoder" ref="messageDecoder"/>
        <property name="type" value="KAFKA"/>
    </bean>
```

RocketMQ Consumer Listener config like this

```xml
    <!-- RocketMQ Consumer Listener -->
    <bean id="messageListener" class="org.darkphoenixs.mq.listener.MQMessageListenerAdapter">
        <property name="consumerAdapter" ref="messageConsumer"/>
        <property name="messageDecoder" ref="messageDecoder"/>
        <property name="type" value="ROCKETMQ"/>
    </bean>
```

_Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._