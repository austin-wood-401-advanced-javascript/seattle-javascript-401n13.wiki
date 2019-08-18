## functions of namespaces: 
### Creating Namespaces
* const myNameSpace = io.of('/namespace');  --> assigns myNameSpace the endpoint of 'namespace' 
Name spaces just work like endpoints or chat rooms depending on how you want your server to be set up. The major difference to remember is that they don't impact the URL like endpoints do. 
This line is usually followed by 
* myNameSpace.on('connection'), function(socket){ //whatever you want it to do when they connect
### Joining rooms
* io.on('connection',function(socket){ socket.join('room name');
### Sending messages to specific rooms
* Just use .to or .in io.to('the room').emit('the event');