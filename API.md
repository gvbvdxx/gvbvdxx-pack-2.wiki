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