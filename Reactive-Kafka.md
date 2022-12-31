**Creating Kafka Connection:**<br>
|Reactor Consumer Config|Apache Config|
|---|---|
|ReceiverOptions(Configuration Properties) ->KafkaReceiver(Interacts with KafkaConsumer)|KafkaConsumer(apache)|

**Subscribing to Topics & Partition:**<br> 
|Reactor Kafka Topic/Partition|Steps|
|-----------------------------|-----|
|Subscribing to 1 Topic|receiverOptions.subscription(Collection.singleton("UserDefined TopicName"))|
|Subscription to Multiple Topics|receiverOptions.subscription(Pattern.compile("demo.*"));|
|Manual Assignment of partition|receiverOptions.assignment(Collections.singleton(new TopicPartition(topic, 0)));<br>//Consumes from Partition0|

**Commit:**<br>

|Reactor Commits|Steps|
|---------------|-----|
|Acknowledge commit|if commit interval and/or commit batch size(both or any 1) is configured acknowledged Offsets will be commited<br>ConsumerRecord.receiverOffSet().acknowledge()|
|Manual Commit|ConsumerRecord.receiverOffSet().commit()<br>Manual Commit is Asynchronous by default|
|Synchronous Commit|ConsumerRecord.receiverOffSet().commit().block()<br>It commits Synchronously|
|Out of Order Commit - Commiting without order|maxDeferredCommit|
|AutoAck of Batch |receiveAutoAck()|
|Atmost Once commit|receiveAtmostOnce()<br>Disadvantages is each record is commited individually<br> New records are not delivered until commit operation succeeds<br>atmostOnceCommitCommitAheadSize<br>|

**Rebalance Measures**
|||
|--|--|
|All acknowledged offsets are committed when partitions are revoked during rebalance and when the receive Flux is terminated||
|Rebalance is delayed by following options <br> maxDelayRebalance<br> commitIntervalDuringDelay<br>| maxDelayRebalance(default 60s) < max.poll.interval.ms <br> commitIntervalDuringDelay(default 100ms)|

