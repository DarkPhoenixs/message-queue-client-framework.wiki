**Factory UML Design**

![image](http://darkphoenixs.org/message-queue-client-framework/uml/factory.png)

Factory is for multiple `Producer` or `Consumer`, use the `producerKey` or `consumerKey` to get them. The `producerKey` default value is _TopicName_, the `consumerKey` is natrual key of your define, such as `messageType` from the MessageBean. 

Factory config with Spring like this:

```xml
<!-- Message Producer Factory -->
<bean id="messageProducerFactory" class="org.darkphoenixs.mq.common.MessageProducerFactory" 
  	init-method="init" destroy-method="destroy">
    <property name="producers"> 
        <array> 
            <ref bean="messageProducer" /> 
        </array> 
    </property> 
</bean> 

<!-- Message Consumer Factory  -->
<bean id="messageConsumerFactory" class="org.darkphoenixs.mq.common.MessageConsumerFactory" 
  	init-method="init" destroy-method="destroy">
    <property name="consumers"> 
        <array> 
            <ref bean="messageConsumer" /> 
        </array>
    </property> 
</bean>
```