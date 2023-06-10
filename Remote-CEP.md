Server-based panel UI for easy updating: move the UI code from locally stored ZXP into server-stored scripts. Run the panel UI from an iframe served from a remote host.

Example: use CEPSparker and create a new project using the IFrameUIServer starter code

Generate the project

Start the server by navigating the Terminal or CMD into IFrameUIServer, then running
```
node server.js
```

Run `localDebugInstall` and then launch InDesign

Bring up the panel. Note how the theme inside the iFrame changes along with the panel's theme.

Click the button to create a new document

Code:

https://github.com/zwettemaan/CEPSparker/tree/master/Templates/%24%24~STARTERCODE%24%24~IFrameUIServer/IFrameUIServer
https://github.com/zwettemaan/CEPSparker/blob/master/Templates/%24%24~STARTERCODE%24%24~IFrameUIServer/IFrameUIServer/root/panelUI.html
https://github.com/zwettemaan/CEPSparker/blob/master/Templates/browser_js/iFrameUI.js
https://github.com/zwettemaan/CEPSparker/blob/e12e5d95bf690ea678f2921dcea39845143aca28/Templates/shared_js/iFrame.js#L515
https://github.com/zwettemaan/CEPSparker/blob/e12e5d95bf690ea678f2921dcea39845143aca28/Templates/shared_js/iFrame.js#L236
https://github.com/zwettemaan/CEPSparker/blob/e12e5d95bf690ea678f2921dcea39845143aca28/Templates/shared_js/iFrame.js#L92

