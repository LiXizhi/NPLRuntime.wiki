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
  - `(worker1)NPLRouter.dll`			-- activate a C++ or C# dll. Please note that, in windows, it looks for NPLRonter.dll; in linux, it looks for ./libNPLRouter.so 
  - `plugin/libNPLRouter.dll`			-- almost same as above, it is recommented to remove the heading 'lib' when loading. In windows, it looks for plugin/NPLRonter.dll; in linux, it looks for ./plugin/libNPLRouter.so

* @param `msg`: it is a chunk of pure data table that will be transmitted to the destination file. 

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

