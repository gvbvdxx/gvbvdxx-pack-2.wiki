This is how you can save time, using Gvbvdxx Pack 2.

# require(<file path>) <function>
Usage: `require(<file path>)`

Requiring a module makes it more organized for gvbvdxx pack 2, here is an example script:

src/index.js
```
var myModule = require("src/myModule.js");

//then you can execute it

myModule("hello world!");
```

src/myModule.js
```
var log = require("log");
function myFunction(message) {
    log.log(message);
}

module.exports = myFunction;
```

Expected output:

[src/myModule.js]: hello world!
# Built-in Gvbvdxx Pack 2 Modules
log: A slightly fancier way to log messages, a way of debugging which files are doing certain things.
file-loader: to read files that are placed in the "src" folder.
elements: to access elements and create elements from a JSON object. (WARNING: SOME THINGS UNTESTED)
globalVars: shared variables across the gvbvdxx pack 2 program, only visible by it. (WARNING: SOME THINGS UNTESTED)
file-loader: to read files that are placed in the "src" folder.
html: used to place HTML strings (WARNING: OLD FEATURE, MIGHT BE BUGGY)

#  Built-in Module: elements - require method
Require method:
```
var elements = require("elements");
```

#  Built-in Module: elements - appendElements()
appends a array elements to the specified element.

usage: 
```
elements.appendElements(<element to append stuff to>,<array of elements to append>);
```
returns: nothing.

#  Built-in Module: elements - createElementsFromJSON()
creates a element using the GP JSON element format.


see [the api for it.](https://github.com/gvbvdxx/gvbvdxx-pack-2-template/blob/15bdf64ff3bbae153db44d4f404d72970b8bf1e9/src/index.js#L5)

usage: 
```
elements.createElementsFromJSON(<array of JSON object defined elements (see link above)>);
```
returns: a array of elements, use the appendElements() for a fast way to append them.

#  Built-in Module: elements - getById()
A shorthand copy of document.getElementById()

usage: 
```
elements.getById(<element id>);
```
returns: the element that has the ID property, or returns null if the element was not found;

#  Built-in Module: elements - getGPId()
Shared only across Gvbvdxx Pack 2, does not get document elements though.
usage: 
```
elements.getGPId(<element id>);
```
returns: the element that has the ID property, or returns null if the element was not found;

#  Built-in Module: elements - setGPId()
Shared only across Gvbvdxx Pack 2, does not set the real element id though.
Use setGPId()
usage: 
```
elements.setGPId(<element id>);
```
returns: nothing

# NOTE
more API docs coming soon.