Consumer config like this

```xml
    <!-- Message Consumer -->
    <bean id="messageConsumer" class="org.darkphoenixs.compatible.MQConsumerDemo">
        <property name="consumerKey" value="XXX"/> <!-- Optional for ConsumerFactory -->
    </bean>
```

_The config is consumer examples above, You can extends `MQConsumerAdapter` to program your consumer. Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._