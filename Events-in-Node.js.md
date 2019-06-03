Events in Node are a method of triggering functions to be performed when a specific event takes place.  An event in the case is any kind of change to a system that may be listened to.  Things like clicking a button, pressing a key, accessing a route, saving to a database, and more can all be considered events.  When an event happens, Node has a built-in system for handling these events that can be expanded to suit or needs.

Node features the EventEmitter class, which can create instance of new events.  When a new EventEmitter instance is created, it is supplied with a specific event to watch out for, and a function to perform when that event is triggered.  
```
const EventEmitter = require('events');
class MyNewEmitter extends EventEmitter {}
const emitter = new MyNewEmitter();
```

The newly created emitter will now contain methods that are used to facilitate this functionality:
##### emitter.on()
This will create an event to watch out for, and provides the function that is performed when triggered.  This function is called a listener.  Functions can be passed anonymously in-line, or by reference.
```
emitter.on('eventName', function(args) {
  console.log(`this happens when an event called eventName is triggered, and will have access to ${args}`);
}
```
##### emitter.emit()
Sends out an event that will be picked up by any listeners, and includes arguments that are passed to it.
```
emitter.emit('eventName', args);
```