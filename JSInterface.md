# JSInterface

JSInterface is a separate component which I wrote a while ago to offer a counter-weight to what CSInterface is for CEP/JS.

JSInterface allows ExtendScript to transparently call into the CEP/JS code using a mechanism that is very similar to how CSInterface works.

From CEP/JS you would call into ExtendScript 

```
var number = 2;
var script = "var result = sqr(" + number + "); var stringResult = '' + result; stringResult";
var csInterface = new CSInterface();
csInterface.evalScript(script, function(result) { console.log(result) }); 
```
