### Event Driven Applications

Dear 301 student

So far in your learning you've handled vanilla event listeners:

##### Vanilla event listeners
```JavaScript
let element = document.getElementById('myID')
element.addEventListener( 'click', function (e) => {
    //do something
});
```

Which have the form of an event (like clicking) triggering a callback function (in this case it's an anonymous in-line function, but it could be a named function).

You've also seen jQuery event listeners:
##### jQuery event listeners
```JavaScript
$('span').on('click', function(e){

});
```
Which have a similar form except that we're selecting the element with jQuery.


You've also seen server event listeners:
##### server route event listeners
```JavaScript
app.get('/about-us', handleAboutUs)
app.post('/about-us', handleAboutUsSubmit)
```
These trigger when someone sends a request (get, post, put, delete, etc) to a route. The route is a unique string named in quotes that links to a handler function (again this can be in-line, inline anonymous, or simply a named function).

Note that when naming a callback function, don't ever include the parenthesis after the name. This is a common error and will effectively tell JavaScript that you want to call the function when that code is compiled, rather than during an event. 

##### event emitters
In 401, you'll make your own event emitters, which behave almost exactly like server routes and look something like follows:

```JavaScript
'use strict';

// node comes with something called "events" which enables the creation of emitters
let nodeEmitter = require('events');

// we use this to create
let events = new nodeEmitter();

// we use the events emitter that we created to listen for events
// the event is tied to the string 'write-file' here
// this is similar to a server route
events.on('write-file', doSomething);

function doSoemthing(parameter1, parameter2){
    // do logic
};

// trigger an event aka "emit" an event
events.emit('write-file', param1, param2);
```

Note how param1 and param2 are defined at the emit location, but NOT at the listener. This is confusing for figuring out what the parameters are.
