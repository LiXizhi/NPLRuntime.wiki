# Build-in NPL CommandLine

## Native Params
The following command line is built-in to NPL executable.

* `bootstrapper="myapp/main.lua"`: set bootstrapper file
* [-d|D] [filename]: -d to run in background (daemon mode), -D to force run in fore ground.
* `dev="C:/MyDev/"`: set dev directory, if empty or "/", it means the current working directory. 
* `servermode="true"`: disable 3D rendering and force running in server mode.
* `logfile="log2016.5.20.txt"`: change default `log.txt` location
* `single="true"`: force only one instance of the executable can be running in the OS.
* `loadpackage="folder1,folder1,..."`: commar separated list of packages to load before bootstrapping. Such as `loadpackage="npl_packages/paracraft/"` `npl_packages/main` is always loaded by default.

## NPL System Module Params
The following params are handled by the NPL system module
* `debug="main"` : enable IPC debugging to the main NPL thread. No performance penalties.
* `resolution="1020 680"`: force window size in case of client application

## Paracraft Module Params
The following params are handled by the Paracraft Package
* `world="worlds/DesignHouse/myworld"` : Load a given world at start up.
* `mc="true"`: force paracraft (in case of running from MagicHaqi directory)
* `httpdebug="true"`: enable npl http debugger console on `http://127.0.0.1:8099`

## Get command line arguments from NPL script
To get a given command line parameter use following.
```lua
-- for example, if you started npl process with `npl param1="abc"`, param1 will be filled with "abc"
local param1 = ParaEngine.GetAppCommandLineByParam("param1", "default_value");
echo(ParaEngine.GetAppCommandLineByParam("bootstrapper", ""))
```
One can also get the full command line string with following function.
```lua
local cmdline = ParaEngine.GetAppCommandLine();
echo(cmdline)
```