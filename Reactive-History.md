|Generation|Name|Working|
|---|---|---|
|RXJava|||
||||
||||
|Fourth Generation|Reactor|Directly interacts with Java Functional API,Completable Future,Stream| 

Need  for Reactive Programming : <br>
 
|Problem|Code|
|--|--|
|1.Normal Java Code <br>Calling 2 API's in sequential flow<br>CPU time is wasted while Waiting for response from 2 API's sequentially|public User getUserDetails(){<br> &nbsp;&nbsp;&nbsp;&nbsp;User user = userService.getUser(userId);<br> &nbsp;&nbsp;&nbsp;&nbsp;UserPreference pref=userPrefService.getPreference();<br>&nbsp;&nbsp;&nbsp;&nbsp;user.setPreference(prefs);<br>}<br>|
|2.Java Code with Completable Future<br>Using Concurrency to parrallelize the above step<br>Even though we are Parallelizing using Concurrency,Still CompletableFuture.allOf() is blocking the thread to get the results of both operation <br><br><br> We can send response from 1 microservice to another as Mono or webflux which is not possible with thread<br>|&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<User> userAsync = CompletableFuture.supplyAsync(()->userService.getUser(userId));<br>&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<UserPreferences> userPrefServiceAsync= CompletableFuture.supplyAsync(()->userPrefService.getPreference());<br>&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<Void> bothFutures=CompletableFuture.allOf(userAsync,userPrefServiceAsync);<br>&nbsp;&nbsp;&nbsp;&nbsp;bothFutures.join(); |

As inorder to avoid the blocking caused in the previous steps,to avoid it we are going with Reactive Programming<br>

What is Reactive Programming:<br>

a)Its similar to Event Driven Programming , but not exactly the same as Event Driven Programming.<br>
b)Reactive is more like Publisher-Subscriber or Source-Sink model<br>
c)It references Java Flow api - Only Subscribtion Interface is used<br> 

|Stream Operator|
|--|
|map|
|filter|
|flatMap|
|findFirst|


Design Patterns:<br>

Two Patterns which we use are<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)Iterator Pattern(Pull)<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Observer Pattern(Push) - Just like Event Driven type , we use Observer Pattern to know whenever we receive new data<br>

Iterator and Observer Pattern are just the opposite of each other . Here is how they are different from each other
 
|Name|Strategy|Usage|
|---|----|---|
|Iterator Pattern|Pull|Whenever we wanted a new msg , we are forcing the sender to send a new msg|
|Observer Pattern|Push|Whenever there is a new msg, we are forced to read the msg|

<img width="526" alt="Screen Shot 2023-01-14 at 7 35 56 PM" src="https://user-images.githubusercontent.com/15185122/212505198-907840e5-67af-4354-915d-e8c9d1c691de.png">

|Mono or Flux|Usage|What it can send|
|--|--|--|
|Mono|Asynchronous Events on 0 or 1 item,<br> Eventhough it can return only 1 item ,that 1 item can be a collection as well|i)Event<br>ii)Complete Event(Terminal Event)<br>iii)Failure Event(Terminal Event)<br>|
|Flux|Asynchronous Events on 0 .. n item <br> It can apply BackPressure|i)Event<br>ii)Complete Event(Terminal Event)<br>iii)Failure Event(Terminal Event)<br>|

|Commands|Usage|
|--|--|
|flux.toStream().toList()|Converting from Flux to Stream, so whole data will be available at a time|
|mono.block()|Getting Integer Variable from Mono(Avoid using block)|
|mono.block(Duration.ofSeconds(5))|Blocking the mono for 5 seconds , if not then throw IllegalStateException|
|mono.blockOptional()|Getting Optional Variable from Mono and retrieving integer from it(Avoid using block)|
|flux.take(3)|Similar to limit() operator in streams|
|flux.log()|It logs inbetween the flux operation in progress|
|flux.distinctUntilChanged()|Restrict only consecutive elements|
|flux.defaultIfEmpty(-1)|For empty flux returning -1|
|flux.count().subscribe(e->sout(e))|Prints the count of flux after last element is received|
|flux.collectList().subscribe()|Collecting all elements of flux as list and print it|
|flux.buffer(2)|Concat 2 flux elements and then only emit<br> Ex: flux.buffer(2).map(list->list.get(0)+list.get(1)).subscribe(e->sout(e)) |
|flux1.zip(flux2)|Combining flux1 & flux2 and waiting until both are complete|
|flux.doOnError(e->sout(e.getMessage()))|It prints the custom Error Msg ,for sending error metrics and flux will stop with real Exception|
|flux.onErrorContinue((e,item)->sout("Error:"+e.getMessage()+item)|Continue even when an error happens(consumer is ok to continue even after error happens)|
|flux.onErrorResume(e->Flux.just(-1,-2))|When Error happens fallback to someother elements|
|flux.doFinally(signalType ->{<br> &emsp;if(signalType == SignalType.ON_COMPLETE){<br> &emsp;&emsp;sout("Done!!!");<br> &emsp;} else if(signalType == SignalType.ON_ERROR) {<br> &emsp;&emsp;sout("Error");<br>&emsp;}<br>}|To print at the end whether flux has completed successfully or not|
|flux.subscribe(s -> System.out.println(s), f -> System.out.println(f), () -> System.out.println("Complete"))|Passing Failure Event,Completion Event as part of regular subscribe|
|Disposable fluxDisposableObj=flux.subscribe();<br> fluxDisposableObj.dispose();<br>|Deleting the Subscription|
|class MySubscribe<T> extends BaseSubscriber<T>{<br>&nbsp;&nbsp;&nbsp;&nbsp;public void hookOnSubscribe(Subscription subscription){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;s.o.p("Subscribed Happened");<br>&emsp;&emsp;request(1);//This is not a pull<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;&nbsp;&nbsp;public void hookOnNext(T value){<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;s.o.p(value.toString() + "received");<br>&emsp;&emsp;request(1);//This is not a pull<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>|request(1) is not a pull strategy,Its requesting push strategy to push only 'n' number of messages at a time<br>This MySubscribe class can be used to replace the lambdas we use inside subsribe();|

|Types of Schedulers|Usage|
|--|--|
|boundedElastic|Network/time-consuming calls|
|parallel|CPU intensive tasks|
|single|Single Dedicated thread for one-off tasks|
|immediate|Current Thread|

|Scheduler Operator|Usage|
|---|--|
|subscribeOn|Upstream|
|publishOn|Downstream|


Inorder to get the final result , we will be blocking mono/flux and getting the result.In that way, the person who made the request(i.e http request) will be returned with the Callback th   

|Tomcat WebServer|Netty WebServer(Reactive Webserver)|
|----------------|---------------|
|A dedicated thread will take care of each http request and will wait for callback from Mono|Handles request in a reactive way , No thread is created and Each request is associated with a Mono/flux in memory, once mono is fulfilled it returns the response back. A dedicated Memory will have http request and will wait for callback from Flux, no thread is waiting for callback response |
|Thread is in blocked state|No Thread is involved for these requests|

**Reference for adding Code:** <br>
```java
Void func(){
	sout(“hello”);
}
```

Mono Operations| Explanation
--|--
Creating Mono|mono.fromsupplier<br>
Converting Mono|flatMap<br>map<br>
Consuming Mono Asynchronously|.subscribe()<br>toFuture()<br>
Consuming from Future|future.thenApply()<br>future.thenAccept()<br>
As reactive doesn't support null values ,we needed to use optional and it helps to identify whether the value is empty|Mono<Optional<String>> mono = Mono.just(Optional.empty());<br>
