I'll explain this by documenting my current 'method-scaffolding'.

The scaffolding below is only partially rolled out in the meta-projects; most methods already have some of these aspects, but not necessarily all aspects of the following code.

The idea is that eventually nearly all methods in CEPSparker and UXPSparker will be using a scaffolding similar to what is shown below.
 
```
/**
 * Something Something!
 * 
 * @function NAMESPACE.methodName
 * 
 * @param {sometype} in_param1 - something something
 * @return {sometype} something something
 */
NAMESPACE.methodName = function methodName(in_param1, in_param2,...) {

    var retVal;

    NAMESPACE.logEntry(arguments);

    do {
        try {
            if (! somePreconditionThatIsAllowedToFail) {
                NAMESPACE.logNote(arguments, "somePreconditionThatIsAllowedToFail failed");
                break;
            }

            if (! somePreconditionThatShouldNotFail) {
                NAMESPACE.logError(arguments, "somePreconditionThatShouldNotFail failed: " + someMoreDataOfInterest);
                break;
            }
...
            ... do the thing ...
            
            retVal = ... the result to pass back ...;
        }
        catch (err) {
            NAMESPACE.logError(arguments, "throws " + err);
        }
    }
    while (false);

    NAMESPACE.logExit(arguments);

    return retVal;
}
```

In more conventional code, the checks for preconditions might result in nested `if` which force the 'meat' of the method to shift to the right of the screen. 

By using this 'non-looping' `do while(false)` we can add a break statement to 'drop off the ladder'. 

The precondition ifs are like the rungs of a ladder and we need to climb down the ladder to get to the meat. 

If anything is wrong, we fall off the ladder towards the `logExit` and `return`.

If there are loops inside the method, I will often break them out into separate functions, to avoid having too many levels of `{}`

