NPL Code Wiki
==================
NPL Code Wiki is a web site which can be served directly from your local computer using NPL Runtime. 
It provides you a way to communicate with NPL Runtime via any web browser. 
* NPL Code Wiki is designed to help people learn and practice NPL programming. 
* It provides a way to inspect the internal states of NPL Runtime via HTTP protocol. 
* Providing an interactive console to edit/debug NPL code at runtime.

## Start Code Wiki
To launch NPL Code Wiki, you need to 
* install [Paracraft](http://www.paracraft.cn) 
* create an empty world
* press F11 to launch. NPL Code wiki will be opened using your default web browser.

You can then enter any NPL code in the console. See below:

![nplconsole](https://cloud.githubusercontent.com/assets/94537/13699921/8e9b88b6-e7b8-11e5-8558-a310642919e9.png)

NPL Code Wiki Source Code is at [script/apps/WebServer](https://github.com/LiXizhi/ParaCraftSDK/tree/master/src/script/apps/WebServer)

Alternatively, you can start it via following code. Press `F12` in any world in Paracraft to enter code.
```
NPL.load("(gl)script/apps/WebServer/WebServer.lua");
WebServer:Start("script/apps/WebServer/admin");
```
## Object Inspector
Click `Menu::View::ObjectInspect` to open `object inspector`. Here you can view and edit all objects in NPL Runtime.

![nplcodewikiobjectinspector](https://cloud.githubusercontent.com/assets/94537/13727921/f45f0af4-e940-11e5-8bea-99486cc686a1.png)

Once you edited a property, a command string is generated on top of the property window. The command string is equivalent to your last operation. In above image, the command string to change the window title is: 
```
/property -all WindowText Paracraft
```
> The server-side NPL code that realized the `Object Inspector` page can be viewed by clicking the `view source` link on the bottom of the web page. This provides you a way to study the NPL implementation of whatever you see in NPL Code wiki web site. 

## The Console Page
Click `Menu::Tools::Console` to open `Console Window`. Here you can enter any NPL code or NPL web page code to be evalulated at runtime. 

For example, enter following code and press `Run as Code` button:
```
print("hello world")
``` 
By default, text is output to `log.txt` file in the current working directory. 

```
alert("hello world")
``` 
The above code will display a message box, if code wiki is launched with Paracraft. 
