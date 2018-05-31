Consumer config like this

```xml
<!-- Message Consumer -->
<bean id="messageConsumer" class="org.darkphoenixs.compatible.MQConsumerDemo">
        <!-- Optional for ConsumerFactory -->
        <property name="consumerKey" value="XXX"/>
</bean>
```

`consumerKey` : the consumer key. (Optional for ConsumerFactory)


_The config is consumer examples above, You can extends `MQConsumerAdapter` to program your consumer. Other configs see the [Configuration wiki](https://github.com/DarkPhoenixs/message-queue-client-framework/wiki/Configuration-Examples)._