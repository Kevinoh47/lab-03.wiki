Kyle Simpson's **Async and Performance**, for my money, is the best resource for learning about Async patterns. He writes clearly, his examples are generally followable, and he takes the topics as deep as pretty much anybody could hope for. He is adept at building up to hard topics, showing how the latest approaches build on earlier patterns.

In **Async and Performance** he leads us through _callbacks_ and their shortcomings. Among those shortcomings: the syntax is convoluted because it does not match up with our linear ways of thinking, and callbacks cause an inversion of control to the external resource being called. One risk of inverting control to the external resources is that callbacks can be less than trustworthy, partly because it may be difficult to guarantee what the external resource will return. What guarantees that the external resource API doesn't change underneath us? What if it async sometimes, and other times it returns synchronously, perhaps by fetching from cache?  ... Probably the biggest problem with callbacks is that if more than one or two need to be managed, we can quickly find ourselves in "callback hell." 

The ES6 native implementation of Promises solves most of these problems. Promises invert the inversion of control, and guarantee that any promise or promise-like construct returns asynchronously. Promises allow us to compose asynchronous calls and responses in an understandable (linear) way, using the .then chaining syntax and resolve/reject callbacks to manage correct results and errors. 

ES6 Promises also come with useful methods such as _Promise.all_ and _Promise.race_. Both .all() and .race() take a single array of Promise instances. Promise.all() works as a gate: once all the promises return, the results are all available to be composed further. Promise.race() works as a latch: once any single one of the promises are returned, the others are abandoned and the fulfilled promise is available. 

An implementation of Promise.all with chained "then" promises to manage the output might look like this (adapted from YDKJS Async and Performance, pg. 95):

> var promise1 = request("http://some.url.1/"); // where request is a promise-aware utility function.
> var promise2 = request("http://some.url.2/"); 
> var promise3 = request("http://some.url.3/"); 

> Promise.all([promise1, promise2, promise3])
>  .then( function(msgs) { return request("http://someurl.4/?v=" + msgs.join(",")) })
>  .then( function(msg) {console.log(msg););


That's all for now.



