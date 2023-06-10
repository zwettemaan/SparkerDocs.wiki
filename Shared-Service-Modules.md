The way this works is to first create a switchboard.

I called it the _mockRouter_.

At the top level, I define a bunch of APIs; for example using the error-first callback convention.

These APIs are documented using JSDoc and present the callable API interface.

The code in each of these API calls will call into the mockRouter. The mockRouter considers a number of options: what context are we in? Are we mocking certain calls or APIs? Depending on the outcome, the mockRouter will then call either an implementation, a mock, or it will call into CSInterface or JSInterface to service the call in 'the other engine'.

If the implementation of the API belongs in either JavaScript or ExtendScript, it is serviced there. The other side will call 'across'.

This allows ExtendScript code to transparently call APIs that might be layered on top of REST-like web-based APIs.

The `CEPSparker` framework contains a sample code for this: select the `XAPIDemo` from the `STARTERCODE` popup.