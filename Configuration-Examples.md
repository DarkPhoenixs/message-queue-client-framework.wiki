**MQProducerDemo**
```java
public class MQProducerDemo extends MQProducerAdapter<String> {

    @Override
    protected String doSend(String message) throws MQException {
        return message;
    }
}
```

**MQMessageEncoderDemo**
```java
public class MQMessageEncoderDemo implements MQMessageEncoderAdapter<String> {

    @Override
    public byte[] encode(String message) throws MQException {
        return message.getBytes();
    }
}
```

**MQConsumerDemo**
```java
public class MQConsumerDemo extends MQConsumerAdapter<String> {

    @Override
    protected void doReceive(String message) throws MQException {
        System.out.println(message);
    }
}
```

**MQMessageDecoderDemo**
```java
public class MQMessageDecoderDemo implements MQMessageDecoderAdapter<String> {

    @Override
    public String decode(byte[] bytes) throws MQException {
        return new String(bytes);
    }
}
```

**MQProducerMain** start after *MQConsumerMain*
```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration({"classpath*:/compatible/applicationContext-{type}-producer.xml"})
public class MQProducerMain {

    @Autowired
    private MQProducerDemo mqProducerDemo;

    @Test
    public void test() throws Exception {

        for (int i = 0; i < 10; i++)

            mqProducerDemo.send("Test Message " + i);

        Thread.sleep(5000);
    }
}
```

**MQConsumerMain** start before *MQProducerMain*
```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration({"classpath*:/compatible/applicationContext-{type}-consumer.xml"})
public class MQConsumerMain {

    @Test
    public void test() throws Exception {

        Thread.sleep(50000);
    }
}
```

**Demo code example**

 - [MQProducerDemo.java](https://github.com/DarkPhoenixs/message-queue-client-framework/blob/master/src/test/java/org/darkphoenixs/compatible/MQProducerDemo.java)
 - [MQConsumerDemo.java](https://github.com/DarkPhoenixs/message-queue-client-framework/blob/master/src/test/java/org/darkphoenixs/compatible/MQConsumerDemo.java)
 - [MQMessageEncoderDemo.java](https://github.com/DarkPhoenixs/message-queue-client-framework/blob/master/src/test/java/org/darkphoenixs/compatible/MQMessageEncoderDemo.java)
 - [MQMessageDecoderDemo.java](https://github.com/DarkPhoenixs/message-queue-client-framework/blob/master/src/test/java/org/darkphoenixs/compatible/MQMessageDecoderDemo.java)

**ActiveMQ config example with Spring**
 
 - [applicationContext-activemq-producer.xml](https://github.com/darkphoenixs/message-queue-client-framework/blob/master/src/test/resources/compatible/applicationContext-activemq-producer.xml)
 - [applicationContext-activemq-consumer.xml](https://github.com/darkphoenixs/message-queue-client-framework/blob/master/src/test/resources/compatible/applicationContext-activemq-consumer.xml)

**Kafka config example with Spring**
 
 - [applicationContext-kafka-producer.xml](https://github.com/darkphoenixs/message-queue-client-framework/blob/master/src/test/resources/compatible/applicationContext-kafka-producer.xml)
 - [applicationContext-kafka-consumer.xml](https://github.com/darkphoenixs/message-queue-client-framework/blob/master/src/test/resources/compatible/applicationContext-kafka-consumer.xml)

**RocketMQ config example with Spring**

 - [applicationContext-rocketmq-producer.xml](https://github.com/darkphoenixs/message-queue-client-framework/blob/master/src/test/resources/compatible/applicationContext-rocketmq-producer.xml)
 - [applicationContext-rocketmq-consumer.xml](https://github.com/darkphoenixs/message-queue-client-framework/blob/master/src/test/resources/compatible/applicationContext-rocketmq-consumer.xml)