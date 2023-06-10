`JSInterface` is a separate component which I wrote a while ago to offer a counter-weight to what CSInterface is for CEP/JS.

`JSInterface` allows ExtendScript to transparently call into the CEP/JS code using a mechanism that is very similar to how CSInterface works.

## Sample Code

There is an example starter project embedded in CEPSparker: select `JSInterfaceDemo` from the `STARTERCODE` dropdown.

## CSInterface

From CEP/JS you can call into ExtendScript, e.g.

```
var number = 2;
var script = "var result = Math.sqrt(" + number + "); var stringResult = '' + result; stringResult";
var csInterface = new CSInterface();
csInterface.evalScript(script, function(result) { console.log(result) }); 
```

Launch InDesign and bring up the ImageBrowser panel we created and installed earlier.

Open a Chrome browser window and visit `http://localhost:8888`

8888 is the port number defined for this panel in the `debug` file.

In the debugger, switch to the console and copy-paste or type

```
var number = 2;
var script = "var result = Math.sqrt(" + number + "); var stringResult = '' + result; stringResult";
SPRK.csInterface.evalScript(script, function(result) { console.log(result) }); 
```

In CEPSparker, there is a global `CSInterface` object stashed into the main namespace.

E.g. if the namespace is the default `SPRK`, you can use `SPRK.csInterface` and avoid having to create a new `CSInterface` object.

This creates a little script, and sends it through from the CEP/JS engine into the ExtendScript engine. 

The CSInterface only handles string values, so we need to encode/decode other values in some way. We can either explicitly make them into a string, as shown here, or use functions like `SPRK.dQ`, `SPRK.sQ`, or `JSON.stringify` to handle the wrapping up.

Try pasting the following into the console:
```
var s = "Hello world";
var script = "var s = " + SPRK.dQ(s) + "; alert(s);";
SPRK.csInterface.evalScript(script); 
```

The CEPSparker meta-project embeds the json2.js (https://github.com/douglascrockford/JSON-js) file to handle JSON in ExtendScript. 

`JSON.parse` is executed in JavaScript code, and fairly slow. I often resort to 
```
var x;
eval("x = " + dataJSON);
```
instead of 
```
var x = JSON.parse(dataJSON);
```

Note that this should only be done when dataJSON is created by (our own) trusted code. If there is any chance that dataJSON contains JSON data that comes from 'somewhere else' the `eval()` approach is a major security problem.

Try pasting the following into the console:
```
var script = "var o = { a : 1, b: 'hello' }; JSON.stringify(o)";
SPRK.csInterface.evalScript(script, function(oJSON) { 
    var o;
    eval("o = " + oJSON);
    console.log(o.b);
}); 
```
Another interesting one:
```
var script = "$.engineName";
SPRK.csInterface.evalScript(script, function(engineName) { 
    console.log(engineName);
}); 
```

# JSInterface

`JSInterface` is the other side of the coin: you can formulate a script in ExtendScript and execute it in the CEP/JS context.

In order for `JSInterface` to work, the panel must be loaded - we cannot call `JSInterface` from a standalone ExtendScript, because there is no-one 'on the other end'.

`JSInterface` is implemented as Node.js module. CEP/JS supports the use of Node.js modules, and modules can be installed via `npm`.