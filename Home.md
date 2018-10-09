# Welcome to the lab-03 wiki!

This lab is all about async. We are going to be practicing reading and writing files, first using callbacks and then refactoring to use promises. 

Ultimately, we will be using **promise.all** to gather up all the disparate asynchronous calls. If there are 50 calls, promise.all allows the results to be gathered in the time it takes for the single slowest async call -- rather than the sum of the call times. This is a huge deal.

In lecture last night (Oct 8) we talked about error-first callbacks, callback hell (when you have to use nested callbacks to orchestrate multiple async calls), and how promises make managing async callbacks more readable. 

We also talked a bit about the JS event loop, and about the call stack (LIFO) and the async queue (FIFO), and how the async queue as it starts to work throws more things back on to the call stack. So complex! 

Primary reading will bey Kyle Simpson's book **Async and Performance**. Luckily for me, Kyle Simpson explains JS better than anybody I've encountered so far. 


