By default, all listeners attached to an event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.

Event driven programming is a logical pattern that uses “listeners” which are just pieces of code that call functions when certain things happen like if the user presses a button. Listeners can look like ``` .on(‘click’,  runClickFunction()) ``` or something similar. 

TCP- Transmission Control Protocol: Sends everything together all at once. This downloads
UDP- User Datagram Protocol: Like netflix where it sends some of it as it goes. This streams.

## The flow: 
App: save() which "emits" data ==> 
Server: Grabs the data with TCP(event listener) , reads it and sees that to do with it ==>
Clients: Connect to the server, wait, hears the event and processes it

