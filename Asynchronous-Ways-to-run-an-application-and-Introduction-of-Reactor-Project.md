There are 3 ways in java inorder to make an application asynchronous , they are by Multi-Threading <br>

|Types|Advantages|Disadvantages|
|-----|----------|-------------|
|Callback api|Asynchronous|Difficult to read and maintain.Called as Callbackhell|
|Future api|1.Java5,<br>2.It prevents interacting with thread<br>|Combining result from multiple threads is not possible|
|Completable Future|1.Java8,<br> 2.Functionalstyle,<br>3.Able to combine Multiple Futures|Waits for entire collection of futures result and respond back|

**Disadvantages of Spring MVC:**

1)Concurrency is limited in Spring MVC.<br>
2)Servlet API at server level is a blocking one, which wastes that thread time.<br>


**Reactive Programming:**<br>

i)Asynchronous and non-blocking<br>
ii)Data driven events/messages<br>
iii)Its an Extension of functional Programming<br>
iv)Back Pressure - We are receiving data in stream(not java8 stream),but the control for receiving the data is present with App, if data is further needed, we call onNext() ,incase if we want to stop then we call onCancel()<br>
v)Its a Push-Pull based data flow model

<img width="383" alt="Screen Shot 2022-03-26 at 10 32 23 AM" src="https://user-images.githubusercontent.com/15185122/160246417-f8452569-9505-4b6c-acd7-f7a6bdff932d.png">

**Applications of Reactive Programming:**

i)Apps with high load and scalability needs to use this.<br>
ii)To overcome the above issues with asynchronous flows , we go with Reactive programming.<br>



