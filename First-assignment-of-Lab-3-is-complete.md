We have a pull request: https://github.com/Kevinoh47/lab-03/pull/1

And Assignment 1 of Lab 3 works correctly: We read a file, overwrite it, and reread it. 

We also allow the user to call the js node file via the console with a command line input parameter to specify the file to read and update, like this:

node edit-file.js 1.txt

The code is structured so that the write is within the scope of the initial read, and the last read is inside the scope of the write. This allows us to use two console log statements that aren't asynchronously running too late. When I first wrote the code, the ending read was logging twice -- because the write would happen before the first console log statement could fire. 

Thanks to Koko for all her help!

So this lab has been a struggle. I don't think the instructions were clear enough, and I confess I am feeling a bit overwhelmed. I spent a good hour and half struggling before I started to get traction on what was actually being asked for -- mainly thanks to TA Koko helping.

But i am learning a lot nonetheless.