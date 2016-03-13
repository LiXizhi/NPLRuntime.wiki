Hello World in NPL
========================

This tutorial demonstrates 
* how to setup a simple development environment 
* write a program that output hello world
* explains the basic concept behind the scene

This article is an aggregates of information you will find in this wiki guide. Skip this tutorial, if you have already read all related pages.

## Setup Development Environment
For more information, see [[Install Guide|InstallGuide]].

* Download [ParacraftSDK](https://github.com/LiXizhi/ParaCraftSDK/archive/master.zip)
  * or you can clone it by running: 
```
git clone https://github.com/LiXizhi/ParaCraftSDK.git
```
* Make sure you have updated to the latest version, by running `./redist/paracraft.exe` at least once
* Run `./NPLRuntime/install.bat`
   * The NPL Runtime will be copied to ./NPLRuntime/win/bin
   * The above path will be added to your %path% variable, so that you can run npl script from any folder.

To write NPL code, we recommend using either or both of following editors (and plugins):
* [Visual Studio Code](https://code.visualstudio.com/): a very good free editor based on [Atom](https://atom.io/)
* [Visual Studio Community Edition](https://www.visualstudio.com/): the free version of `visual studio`
  * In visual studio, select `menu::Tools::Extensions`, and search online for `npl` to install following plugins:
     * [NPL/Lua language service for visual studio](https://visualstudiogallery.msdn.microsoft.com/7782dc20-924a-4726-8656-d876cdbb3417)
     * [NPL Debugger for visual studio](https://visualstudiogallery.msdn.microsoft.com/7ebe665c-4f1d-41fd-91e1-52176cf2d9db)

## Hello World Program

Run in command line `npl helloworld.lua`. 
The content of `helloworld.lua` is like this:
~~~lua
print("hello world");
~~~

> If `npl` command is not found, make sure `./NPLRuntime/win/bin` in the install directory of ParacraftSDK is added to %path%. Or you can simply place your file under above directory and run from there.
