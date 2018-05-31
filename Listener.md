Consumer Listener config like this

```xml
    <!-- Consumer Listener -->
    <bean id="messageListener" class="org.darkphoenixs.mq.listener.MQMessageListenerAdapter">
        <property name="consumerAdapter" ref="Your message consumer"/>
        <property name="messageDecoder" ref="Your message decoder"/>
        <property name="model" value="MODEL_1 or MODEL_2"/>
        <property name="batch" value="BATCH or NON_BATCH"/>
        <property name="type" value="ACTIVEMQ or KAFKA or ROCKETMQ"/>
    </bean>
```

_Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._