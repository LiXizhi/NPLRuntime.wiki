# Debugging And Logs
There are many ways to debug your NPL scripts, such as
-- printing logs at compile time or execute code at runtime, via [NPL Code Wiki](NPLCodeWiki).
-- using HTTP GUI debugger via [NPL Code Wiki](NPLCodeWiki) or using a GUI debugger like visual studio or vscode, etc.  

## Logs in NPL
`log.txt` file is the most important place to look for errors. When your application starts, NPL runtime will create a new `log.txt` in the current working directory.

## The Debug Library
There is a helper library for debugging code [here](https://github.com/NPLPackages/main/blob/master/script/ide/debug.lua).
For example, you can print call stack to log file like below. 

```lua
echo(commonlib.debugstack(2, 5, 1))
```
### Avoid Tail Call
When using luajit, callstack and GUI debugging is not available in the function where you are doing a tail call, see [here](https://www.freelists.org/post/luajit/setfenv-with-tail-calls,1). 

One can avoid tail call by adding () like below if your tail function has zero or 1 return value
```lua
function print_error_call_stack()
   echo({"error back tracing", commonlib.debugstack(2, 5, 1)})
end

function some_function_wrong()
   return print_error_call_stack();  -- this is tail call. stack info of this calling fucntion is lost
end
some_function_wrong()

function some_function_right()
   return (print_error_call_stack());  -- this is not a tail call. stack info of calling function is preserved
end
some_function_right()
```

### Rule of Silence
The entire Unix system is built on top of the philosophy of [rule of silence](http://www.linfo.org/rule_of_silence.html), which advocates every program to output nothing to standard output unless absolutely necessary. 

So by default, NPL runtime output nothing to its standard output. All NPL output API like `log`, `print`, `echo` write content to `log.txt` instead of standard output. There is only one hidden API `io.write` which can be used to write to standard output. 

By default, NPL runtime and its libraries output many lines to log files. This log file can grow big if your server runs for days. There are two ways to deal with it: one is to use a timer (or external shell script) to backup or redirect `log.txt` to a different file every day; second is to change the default log level to `error`, which only output fatal errors to `log.txt`. Application developers can also write their own logs to several files simultaneously, please see `script/ide/log.lua` for details.

When application starts, one can also change the default log file name, or whether it will overwrite existing `log.txt` or append to it. Please refer to log interface C++ API for details.

### Use Logs For Debugging
The default log level of NPL is `TRACE`, which will write lots of logs to `log.txt`. At development time, it is good practice to keep this file open in a text editor that can automatically refresh when file content is changed. 

When you feel something goes wrong, search for `error` or `runtime error` in `log.txt`. NPL Code Wiki provide a log page from `menu:view:log`, where you can filter logs. See below:

![image](https://cloud.githubusercontent.com/assets/94537/19139724/831513b8-8bb9-11e6-9121-a736b100fcb2.png)

Many script programmers prefer to insert `echo({params, ...})` in code to output debug info to `log.txt`, and when code is working, these `echo` lines are commented out. 

A good practice is to insert permanent log line with debug level set to `debug` like `LOG.std(nil, "debug", "modulename", "some text", ...)`.

### Use NPL Console For Debugging
There are two versions of NPL console. 
- One is build-in console. One can invoke it by pressing `F12` in paracraft. 
- The other is HTTP console. One can invoke it by pressing `F11` in paracraft. 

One can run any code or web page at runtime. One can also debug these temporary code by opening the file `temp/console.lua` in HTTP debugger. See [NPL Code Wiki](NPLCodeWiki) for more information.

## Use A Graphical Debugger

### HTTP Debugger in NPL Code Wiki
Sometimes inserting temporary log lines into code can be inefficient. One can also use NPL HTTP debugger to debug code via HTTP in a HTML5 web browser with nice GUI. NPL HTTP Debugger allows you to debug remote process, such as debugging linux/android/ios NPL process on a windows or mac computer. See [NPLCodeWiki](NPLCodeWiki) for details.

![npldebugger](https://cloud.githubusercontent.com/assets/94537/14600035/5c626b10-058d-11e6-886f-be5954010bf4.png)

If you have installed [NPL/Lua language service for visual studio](https://visualstudiogallery.msdn.microsoft.com/7782dc20-924a-4726-8656-d876cdbb3417), one can set HTTP-based breakpoints directly inside visual studio. 

In visual studio, open your NPL script or page file, right click the line where you want to set a breakpoint, and from the context menu, select `NPL Set Breakpoint Here`.  

![setbreakpoint](https://cloud.githubusercontent.com/assets/94537/16826877/ccc6e736-49b3-11e6-9937-a72703a84ef2.png)

If you have started your NPL process and start the default web server, visual studio will open the HTTP debugger page with your default web browser. This is usually something like `http://localhost:8099/debugger`. Breakpoints will be automatically set and file opened in the browser.

![httpdebugger](https://cloud.githubusercontent.com/assets/94537/16826881/d7df6e04-49b3-11e6-881b-7c07324994d4.png)

#### start http web server for debugging 
If you are running paracraft, one can also add `httpdebug="true"` to the command line to automatically start the default web server at port 8099 on startup. Or in your custom app, one can manually call `WebServer:Start("script/apps/WebServer/admin", host, port);` like below to start the web server. 

```lua
-- force debugger interface at startup
if(ParaEngine.GetAppCommandLineByParam("httpdebug", "") == "true") then
	local host = "127.0.0.1";
	local port = "8099"; -- if port is "0", we will not listen for incoming connection
	NPL.load("(gl)script/apps/WebServer/WebServer.lua");
	WebServer:Start("script/apps/WebServer/admin", host, port);
	LOG.SetLogLevel("DEBUG");
	LOG.std(nil, "debug", "main_loop", "NPL Network Layer is started  %s:%s", host, port);
end
```
### NPL Debug Extension for Vscode
![image](https://user-images.githubusercontent.com/94537/36574326-26ff294c-1880-11e8-9e4b-7e90a67c23d9.png)
For more, information, please see https://github.com/tatfook/vscode-npl-debug

### Debugger Plugin for Visual Studio 
> Visual studio plugin is NO longer supported. Please use NPL http debugger in web browser. We may resume this plugin dev in future. 

We also provide open source NPL debugger plugins that are integrated with visual studio and vscode, see [InstallGuide](InstallGuide) for details.However, it is a little complex to install visual studio debugger plugin, please follow instruction [here: How To Install NPL Debugger for VS](https://visualstudiogallery.msdn.microsoft.com/7ebe665c-4f1d-41fd-91e1-52176cf2d9db)

Once installed, you can debug by selecting from visual studio menu `Tools::Launch NPL Debugger...`

![vsdebugger](https://xizhi.gallerycdn.vsassets.io/extensions/xizhi/nplluadebuggerpackage/2.0.1/1482138757592/188982/1/NPLDebugger1.png)

## Debugging NPL packages
To write and debug NPL packages, one can start NPLRuntime in a development directory like below. Git clone all your packages to `npl_packages/` folder. For example, your dev directory `c:\myproject\` may look like below. 
```
npl_packages/main/
npl_packages/paracraft/
main_*.pkg <-- precompiled package which you may not have source code
other resource or executable data files
```
Then you can start debugging code via command 
```
[your_exe] dev="c:\myproject\"
``` 
It is important to start using `dev` parameter, otherwise `main_*.pkg` has higher priority than package search path if dev is not specified. 

Optionally, one can force loading package during start up with command line like:
```
[your_exe] dev="c:\myproject\" loadpackage="npl_packages/main/,npl_packages/paracraft/"
```
For more information on debugging related command line parameter, please refer to [command line](NPLCommandLine)
