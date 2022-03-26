Steps to make an application as Reactive<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Server is non-blocking - Netty Server<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Code is non-blocking<br>

**Netty Server:**<br>

i)**Netty** is a non-blocking server which uses Event loop model.<br>
ii)In this a single request is not assigned to any thread, instead they are assigned to a event loop<br>
iii)Its an embedded server for running Spring webflux.<br>

**Reactive Programming:**<br>
i)It uses Project Reactor framework.


**Reactive Streams:**<br>
There are 4 interfaces

|Interfaces|Methods|Usage|
|----------|------|---------|
|Publisher|subscribe()|DataSource - Database or RemoteService|
|Subscriber|onSubscribe()<br>onNext()<br>onError()<br>onComplete()<br>|<br>Data Sent to Caller from DataSource<br><br>DataSource Notifies there is no more data|
|Subscription|request()<br>cancel()<br>|Once the caller is ready to consume data, then this request is initiated from Caller to DataSource<br>Caller when doesn't needs any more data , then cancel() is called|
|Processor||

**Success flow:**
<img width="411" alt="Screen Shot 2022-03-26 at 1 44 25 PM" src="https://user-images.githubusercontent.com/15185122/160252968-2432c5ad-3c08-499e-863d-f501e90d1b20.png">

**Failure flow:**

i)Incase of RuntimeException happens , it will be sent in the same format as regular data from datasource.(which is different from Traditional code flow)<br>
ii)But once an error is thrown, then that subscribers subscription won't work as reactive stream is dead.<br>
<img width="410" alt="Screen Shot 2022-03-26 at 1 48 12 PM" src="https://user-images.githubusercontent.com/15185122/160253100-196b90b2-83eb-4933-947a-ea321bb31504.png">


