Both `UXPScriptSparker` and `CEPSparker` provide build scripts. 

These scripts will build a distributable .zip file with a release version of the project.

Prior to building, you might want to set or adjust the version number of the build. 

The version number is determined by a pair of files in the `BuildSettings` folder. 

Open and adjust the two `buildSettings` files. There is a `.bat` and a `.command` file, both need to be adjusted. 

## UXPScriptSparker

Run the `build` script. This will create a `build` subfolder in which you can find the distributable .zip file.

## CEPSparker

For `CEPSparker` you also need the `ZXPSignCmd` tool, and a self-signed certificate. 

The `devtools` folder contains scripts that will handle these two requirements for you (`downloadZXPSignCmd` and `makeSelfSignedCert`). 

You only need to run these once. Once the tool and the certificate are installed, you don't need these scripts any more.

Run the `zxpBuild` script. This will create a `build` subfolder in which you can find the distributable .zip file.

