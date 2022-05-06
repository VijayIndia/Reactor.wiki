Steps to make an application as Reactive<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Server is non-blocking - Netty Server<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Code is non-blocking<br>

|Traditional Server|Reactive Server|
|------------------|---------------|
|i)It follows Thread per Request Model<br>|i)It follows Event Loop Model(Like Round Robin).Each request is assigned to this Event-Loop instead of each Thread<br>ii)It contains 2 Thread pools/group <br>&nbsp;&nbsp;&nbsp;&nbsp;a)Boss ThreadGroup - Listening on Socket,SSL,TCL<br>&nbsp;&nbsp;&nbsp;&nbsp;b)Worker Thread Group - Read/Processing/Response requests|
|ii)There will be 200 threads by default where all threads will be occupied in case of heavy loads |ii)Only 4 Threads are used(each core provides 1 thread) and it won't be occupied, it will make sure it won't block|
|iii)For microservice architecture with large number of in-network calls, as threads are busy and waiting for threads causes huge delays|iii)For microservice architecture asynchronous calls , this is most efficient non-blocking technique|
|iv)Threads used are occupied and waiting for response from external services|iv)Threads are unoccupied and it will continue working on other tasks until the thread is notified|
|v)Tomcat is embedded server for Spring-web|v)Netty is embedded server for Spring-webflux|

**Reactive Manifesto:**<br>
Project Reactor framework and its Manifesto<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Responsive** - Keeping things lazy and responding as expected asap.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Resilient** - Staying responsive on failures<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Elastic** - Staying responsive under varying load<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Message Driven** - Loosely coupled and non-asynchronous way, backpressure(responding based on consumers demand) 

Spring Web Reactive implements Project Reactor(From Spring 5)

**Reactive Streams:**<br>
There are 4 interfaces

|Interfaces|Methods|Usage|
|----------|------|---------|
|Publisher|subscribe()|DataSource - Database or RemoteService|
|Subscriber|onSubscribe()<br>onNext()<br>onError()<br>onComplete()<br>|<br>Data Sent to Caller from DataSource<br><br>DataSource Notifies there is no more data|
|Subscription|request()<br>cancel()<br>|Once the caller is ready to consume data, then this request is initiated from Caller to DataSource<br>Caller when doesn't needs any more data , then cancel() is called|
|Processor||

**Success flow:**<br>
<img width="411" alt="Screen Shot 2022-03-26 at 1 44 25 PM" src="https://user-images.githubusercontent.com/15185122/160252968-2432c5ad-3c08-499e-863d-f501e90d1b20.png">

**Failure flow:**<br>

i)Incase of RuntimeException happens , it will be sent in the same format as regular data from datasource.(which is different from Traditional code flow)<br>
ii)But once an error is thrown, then that subscribers subscription won't work as reactive stream is dead.<br>
<img width="410" alt="Screen Shot 2022-03-26 at 1 48 12 PM" src="https://user-images.githubusercontent.com/15185122/160253100-196b90b2-83eb-4933-947a-ea321bb31504.png">


