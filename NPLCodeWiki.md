NPL Code Wiki
==================
NPL Code Wiki is a web site which can be served directly from your local computer with NPL Runtime. 
It provides you with a way to communicate with NPL Runtime using your web browser. As its name implies, NPL code wiki allows you to view the server source code of each web page on the bottom. 
* NPL Code Wiki is designed to help people learn and practice NPL programming. 
* It provides a way to inspect interval state of NPL runtime via HTTP protocol. 
* Providing a interactive console to edit/debug NPL code at runtime.

## Start Code Wiki
To launch NPL Code Wiki, you need to 
* install [Paracraft](http://www.paracraft.cn) 
* create an empty world
* press F11 to launch [[NPL Code Wiki|NPLCodeWiki]].

You can then enter any NPL code in the console. See below:

![nplconsole](https://cloud.githubusercontent.com/assets/94537/13699921/8e9b88b6-e7b8-11e5-8558-a310642919e9.png)

NPL Code Wiki Source Code is at [script/apps/WebServer](https://github.com/LiXizhi/ParaCraftSDK/tree/master/src/script/apps/WebServer)

Alternatively, you can start it via following code. Press `F12` in any world in Paracraft to enter code.
```
NPL.load("(gl)script/apps/WebServer/WebServer.lua");
WebServer:Start("script/apps/WebServer/admin");
```
