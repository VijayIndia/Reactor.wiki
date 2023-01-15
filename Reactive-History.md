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
|2.Java Code with Completable Future<br>Using Concurrency to parrallelize the above step<br>Even though we are Parallelizing using Concurrency,Still CompletableFuture.allOf() is blocking the thread to get the results of both operation |&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<User> userAsync = CompletableFuture.supplyAsync(()->userService.getUser(userId));<br>&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<UserPreferences> userPrefServiceAsync= CompletableFuture.supplyAsync(()->userPrefService.getPreference());<br>&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<Void> bothFutures=CompletableFuture.allOf(userAsync,userPrefServiceAsync);<br>&nbsp;&nbsp;&nbsp;&nbsp;bothFutures.join(); |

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

|Mono or Flux|Usage|
|--|--|
|Mono|Asynchronous Events on 0 or 1 item,<br> Eventhough it can return only 1 item ,that 1 item can be a collection as well|
|Flux|Asynchronous Events on 0 .. n item <br> It can apply BackPressure|

|Commands|Usage|
|--|--|
|flux.toStream().toList()|Converting from Flux to Stream, so whole data will be available at a time|
|mono.block()|Getting Integer Variable from Mono(Avoid using block)|
|mono.blockOptional()|Getting Optional Variable from Mono and retrieving integer from it(Avoid using block)|
|||

