RocketMQ DefaultMQProducer, config like this

```xml
<!-- RocketMQ DefaultMQProducer-->
<bean id="rocketmqProducer" class="org.apache.rocketmq.client.producer.DefaultMQProducer" init-method="start"
          destroy-method="shutdown">
        <property name="producerGroup" value="prospringtest"/>
        <property name="namesrvAddr" value="Your address"/>
</bean>
```

RocketMQ TransactionMQProducer, config like this

```xml
<!-- RocketMQ TransactionMQProducer-->
<bean id="rocketmqProducer" class="org.apache.rocketmq.client.producer.TransactionMQProducer" init-method="start"
          destroy-method="shutdown">
        <property name="producerGroup" value="prospringtest"/>
        <property name="namesrvAddr" value="localhost:9876"/>
        <property name="transactionCheckListener" ref="Your listener"/>
</bean>
```



_Other config see [Apache RocketMQ](http://rocketmq.apache.org/)._