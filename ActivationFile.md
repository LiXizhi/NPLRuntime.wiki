File Activation
----------------
NPL can communicate with remote NPL script using the `NPL.activate` function. It is a powerful function, and is available in C++, mono plugin too. 

## Basic Syntax
Like in neural network, all communications are asynchronous and uni-directional without callbacks. Although the function does return a integer value. Please see `NPL Reference` for details. 
```
NPL.activate(url, {any_pure_data_table_here, })
```
```
@param url: `[machine_name:](thread_name)filename`
```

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

