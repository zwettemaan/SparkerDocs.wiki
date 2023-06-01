Preparation for the hands on session: https://coppieters.nz/?p=696

[CEPSparker and UXPScriptSparker](https://github.com/zwettemaan/SparkerDocs/wiki/0100)

[Consistency](https://github.com/zwettemaan/SparkerDocs/wiki/0150)

[Do Try! Catch While False](https://github.com/zwettemaan/SparkerDocs/wiki/0170)

[Hands On UXPScriptSparker](https://github.com/zwettemaan/SparkerDocs/wiki/0200)

[Don't Copy to Debug](https://github.com/zwettemaan/SparkerDocs/wiki/0300)

[ExtendScript Debugging](https://github.com/zwettemaan/SparkerDocs/wiki/0400)

[UXPScript Debugging](https://github.com/zwettemaan/SparkerDocs/wiki/0500)

[Logging](https://github.com/zwettemaan/SparkerDocs/wiki/0600)

[Comments](https://github.com/zwettemaan/SparkerDocs/wiki/0700)

[Constants and Configuration](https://github.com/zwettemaan/SparkerDocs/wiki/0800)

[Namespacing Modules Reduce globals](https://github.com/zwettemaan/SparkerDocs/wiki/0900)

[DRY (Don’t Repeat Yourself)](https://github.com/zwettemaan/SparkerDocs/wiki/1000)

[JSDoc, VSCode, TypeScript](https://github.com/zwettemaan/SparkerDocs/wiki/1100)

[Hands On CEPSparker](https://github.com/zwettemaan/SparkerDocs/wiki/1200)

[Debugging CEP](https://github.com/zwettemaan/SparkerDocs/wiki/1300)

[JSInterface](https://github.com/zwettemaan/SparkerDocs/wiki/1400)

[Building](https://github.com/zwettemaan/SparkerDocs/wiki/1500)

# Shared Service Modules: transparently call across divides into services provided in server, ExtendScript or CEP JavaScript code.
– allow ExtendScript to call Node/JS functions
– allow server-based code running in an iframe to call ES functions
– …
Efficient debugging, e.g.
– how to debug the startup code for a panel
– in a single debug session, debug ExtendScript, CEP JavaScript and browser-side JavaScript, all at the same time. This technique only applies to some Creative Cloud apps.

# Testing

Test-driven code: write self-testing code

# Debug instrumentation

do while false, try catch

I prefer to see exceptions as something exceptional - i.e. my code will try very hard to NOT throw, and throw/catch is merely an extra safety net to help me catch bugs I did not anticipate.

Write defensive, self-debugging code by adding debug instrumentation

# Remote in CEP

Server-based panel UI for easy updating: move the UI code from locally stored ZXP into server-stored scripts. Run the panel UI from an iframe served from a remote host.

CEPSparker: hit the ground running and generate full-fledged starter code for an extension for any of the Creative Cloud apps.
JSInterface – the counterpart to CSInterface: Tap the full power of Node/JS from ExtendScript. Make asynchronous calls from ExtendScript into Node/JS.
Mix and match ExtendScript, CEP JavaScript and UXPScript
Efficient logging
If there is interest:

Writing ExtendScript DLLs: how to easily enhance ExtendScript with C++.
TypeScript-enabled CEP development
Transmogrifying InDesign EPUB output
Interesting stuff you can do with InDesign IDML files

# InDesign Debugging in CEP/JS/ExtendScript

The CEPSparker meta-project 
```
defaults write "com.adobe.indesign" NSAppSleepDisabled -bool YES
```
