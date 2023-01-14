|Generation|Name|Working|
|---|---|---|
|RXJava|||
||||
||||
|Fourth Generation|Reactor|Directly interacts with Java Functional API,Completable Future,Stream| 

Its similar to Event Driven Programming , but not exactly the same as Event Driven Programming.

Need  for Reactive Programming : <br>
 
|Problem|Code|
|--|--|
|1.Normal Java Code <br>Calling 2 API's in sequential flow<br>CPU time is wasted while Waiting for response from 2 API's sequentially|public User getUserDetails(){<br> &nbsp;&nbsp;&nbsp;&nbsp;User user = userService.getUser(userId);<br> &nbsp;&nbsp;&nbsp;&nbsp;UserPreference pref=userPrefService.getPreference();<br>&nbsp;&nbsp;&nbsp;&nbsp;user.setPreference(prefs);<br>}<br>|
|2.Java Code with Completable Future<br>Using Concurrency to parrallelize the above step<br>Even though we are Parallelizing using Concurrency,Still CompletableFuture.allOf() is blocking the thread to get the results of both operation |&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<User> userAsync = CompletableFuture.supplyAsync(()->userService.getUser(userId));<br>&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<UserPreferences> userPrefServiceAsync= CompletableFuture.supplyAsync(()->userPrefService.getPreference());<br>&nbsp;&nbsp;&nbsp;&nbsp;CompletableFuture<Void> bothFutures=CompletableFuture.allOf(userAsync,userPrefServiceAsync);<br>&nbsp;&nbsp;&nbsp;&nbsp;bothFutures.join(); |

As inorder to avoid the blocking caused in the previous steps,to avoid it we are going with Reactive Programming<br>
 