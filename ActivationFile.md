File Activation
----------------
NPL can communicate with remote NPL script using the `NPL.activate` function. It is a powerful function, and is available in C++, mono plugin too. 

## Basic Syntax
Like in neural network, all communications are asynchronous and uni-directional without callbacks. Although the function does return a integer value. Please see `NPL Reference` for details. 
```
NPL.activate(url, {any_pure_data_table_here, })
```
* @param `url`: a globally unique name of a NPL file name instance. The string format of an NPL file name is like below. ```[(sRuntimeStateName|gl)][sNID:]sRelativePath[]```
the following is a list of all valid file name combinations: 
  - `user001@paraengine.com:script/hello.lua`	-- a file of user001 in its default gaming thread
  - `(world1)server001@paraengine.com:script/hello.lua`		-- a file of server001 in its thread world1
  - `(worker1)script/hello.lua`			-- a local file in the thread worker1
  - `(gl)script/hello.lua`			-- a glia (local) file in the current runtime state's thread
  - `script/hello.lua`			-- a file in the current thread. For a single threaded application, this is usually enough.
  - `(worker1)NPLRouter.dll`			-- activate a C++ file. Please note that, in windows, it looks for NPLRonter.dll; in linux, it looks for ./libNPLRouter.so 
  - `(worker1)DBServer.dll/DBServer.DBServer.cs`  -- for C# file, the class must have a static activate function defined in the CS file. 

* @param `msg`: it is a chunk of pure data table that will be transmitted to the destination file. 

## Neuron File
Only files associated with an activate function can be activated.  This is done differently in NPL/C++/C# plugin

* In NPL, it is most flexible by using the build-in `NPL.this` function
```lua
local function activate()
   -- input is passed in a global "msg" variable
   echo(msg);
end
NPL.this(activate);
```

* In NPL's C++ plugin, you need to define a `C` function. Please see ParacraftSDK's example folder for details.
* In NPL's mono C# plugin, you simply define a class with a static `activate` function. Please see ParacraftSDK's example folder for details.

## Neuron File Visibility
For security reasons, all neuron files can be activated by other files in the same process. This includes scripts in other local threads of the same process. See also [[MultiThreading]].

To expose script to remote computers, one needs to do two things. 
* one is to start NPL server by listening to an IP and port: NPL uses TCP protocol for all communications.  
* second is to tell NPL runtime that a given file is a `public neuron file`.

See below: 
```
NPL.StartNetServer("0.0.0.0", 8080);
NPL.AddPublicFile(filename, id);
```
* "0.0.0.0" means all IP addresses, one can also use "127.0.0.1", "localhost" or whatever IP addresses. 
* 8080: is the port number. Pick any one you like.

The second parameter to `NPL.AddPublicFile` is an integer, which is transmit on behalf of the long filename to save bandwidth. So it must be unique if you add multiple public files. 

## Trusted Connections and NID
In the receiver's activate function, it can assign any name or `nid` to incoming connection's NPL runtime. 


## Example
Now, here comes a more complicated helloworld. It turns an ordinary `helloworld.lua` file into a neuron file, by associating an `activate` function with it. The file is then callable from any NPL thread or remote computer by its NPL address(url). 
~~~lua
local function activate()
   if(msg) then
      print(msg.data or "");
   end
   NPL.activate("(gl)helloworld.lua", {data="hello world!"})
end
NPL.this(activate);
~~~
