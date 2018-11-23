I was more or less able to get through the first two assignments early on, but it took way too long.

Finally I returned to the lab to tackle the rest, and had to reference and work through the solution code -- it still took way too long. 

The cool thing though was that the lab clearly shows first how asynchronous calls can easily arrive out of order, especially if you are making external calls such as reading files from the file system. And then (pun intended), promises certainly make the management of those asynchronous calls easier to understand, and to martial them in the expected order.

The idea of Promise.All is brilliant: you can now make as many async calls as needed; they all go out, and we can manage the results as quickly as the slowest async call.

