Both meta-projects, _CEPSparker_ and _UXPScriptSparker_, are set up to avoid 'install to debug' or 'copy to debug'. 

In my experience, many developers will take their source code and then install it into the target Creative Cloud application, duplicating a whole host of files in the process. 

Having two copies of source code on your computer is an invitation for disaster. 

In the past, I used this approach too and invariably found myself editing the wrong copy of the source code, as I was stepping in the debugger and making tweaks to the installed code rather than the code in the repository.

The helper scripts in the Sparker meta-projects instead use symbolic links to make the source code 'appear' in the application's designated folders, so there is ever only one copy of the source code and any changes you'd make will be to the actual source code in the local copy of the repository.

CEP Panel debugging relies on an invisible `.debug` file in the installed extension folder to specify the port used for opening a debug session in the browser. 

In order to make this file a little easier to handle, CEPSparker uses the file name `debug` rather than `.debug` in the source folder. The `.debug` file in the extension folder is just a symbolic link to the `debug` file in the project source folder.