## NPL Load File
In NPL code, one may call something like `NPL.load("script/ide/commonlib.lua")` to load a file. 
All NPL code needs to be compiled in order to run. `NPL.load` does following things automatically for you. 
- find the correct file either in NPL zip package or according to NPL search path defined in [[npl_packages]] and automatically use precompiled binary version (`*.o`) if available (see [[DeployGuide]]).
- automatically resolve recursion.(such as File A load File B, while B also load A).
- compiles the script code if not yet compiled
- The first time code is compiled, it also execute the code chunk in protected mode with `pcall`. In most cases,  this means injecting new code to the global table, so that one can later use them. 
- it can also be used to load `C++/Mono C#/NPL packages`

```cpp
/**
load a new file (in the current runtime state) without activating it. If the file is already loaded,
it will not be loaded again unless bReload is true. 
IMPORTANT: this function is synchronous; unlike the asynchronous activation function. 
LoadFile is more like "include in C++".When the function returns, contents in the file is loaded to memory. 
@note: in NPL/lua, function is first class object, so loading a file means executing the code chunk in protected mode with pcall, 
in most cases,  this means injecting new code to the global table. Since there may be recursions (such as A load B, while B also load A), 
your loading code should not reply on the loading order to work. You need to follow basic code injection principles.
For example, commonlib.gettable("") is the the commended way to inject new code to the current thread's global table. 
Be careful not to pollute the global table too much, use nested table/namespace. 
Different NPL applications may have their own sandbox environments, which have their own dedicated global tables, for example all `*.page` files use a separate global table per URL request in NPL Web Server App.
@note: when loading an NPL file, we will first find if there is an up to date compiled version in the bin directory. if there is, 
we will load the compiled version, otherwise we will use the text version.  use bin version, if source version does not exist; use bin version, if source and bin versions are both on disk (instead of zip) and that bin version is newer than the source version. 
e.g. we can compile source to bin directory with file extension ".o", e.g. "script/abc.lua" can be compiled to "bin/script/abc.o", The latter will be used if available and up-to-date. 
@param filePath: the local relative file path. 
If the file extension is ".dll", it will be treated as a plug-in. Examples:
	"NPLRouter.dll"			-- load a C++ or C# dll. Please note that, in windows, it looks for NPLRonter.dll; in linux, it looks for ./libNPLRouter.so 
	"plugin/libNPLRouter.dll"			-- almost same as above, it is reformatted to remove the heading 'lib' when loading. In windows, it looks for plugin/NPLRonter.dll; in linux, it looks for ./plugin/libNPLRouter.so
@param bReload: if true, the file will be reloaded even if it is already loaded.
   otherwise, the file will only be loaded if it is not loaded yet. 
@remark: one should be very careful when calling with bReload set to true, since this may lead to recursive 
	reloading of the same file. If this occurs, it will generate C Stack overflow error message.
*/
NPL.load(filePath, bReload)
```

### Code Injection Model
Since, in NPL/lua, table and functions are first class object, we use a very flexible code injection model to manage all dynamically loaded code during the life time of an application. 

To inject new code, we use method like `commonlib.gettable`, `commonlib.inherit`, please see [[ObjectOriented]] for details. The developer should ensure they inject their code with unique names (such as `CompanyName.AppName.ModuleName` etc). In other words, do not pollute the global table. 

To reference these code, the user needs to call `NPL.load` as well as `commonlib.gettable` to create a local stub variable in the file scope. Please note, due to `NPL.load` order, the stub may be created before the actual code is injected into it. 

For example, you have a class file in `script/MyApp/MyClass.lua` like below
```lua
local MyClass = commonlib.inherit(nil, commonlib.gettable("MyApp.MyClass"));

MyClass.default_param = 1;

-- this is the constructor function.
function MyClass:ctor()
   self.map = {};
end

function MyClass:init(param1)
   self.map.param1 = param1;
   return self; 
end

function MyClass:Clone()
   return MyClass:new():init(self:GetParam());
end

function MyClass:GetParam()
   return self.map.param1;
end
```

To use above class,  one may use
```lua
NPL.load("(gl)script/MyApp/MyClass.lua")
local MyClass = commonlib.gettable("MyApp.MyClass");

local UserClass = commonlib.inherit(nil, commonlib.gettable("MyApp.UserClass"));

function UserClass:ctor()
   self.map = MyClass:new();  -- use another class
end
```

> please see [[ObjectOriented]] for details. 

### Do not Use `require`
> Say it again: **Do not Use `require`**

`require` is the Lua's way to load a module. However, one should only use it to load C++ plugins, never use it for your own native NPL scripts. `require` is ugly, and rated low in community. Its implementation is same, but use a similar global hidden table, whose logic you never know, in a flat manner. 

Moreover, some application may need to create sandbox environment to isolate code execution (code are injected to specified global table), using `require` give you no control of code injection. 

Different NPL applications may have their own sandbox environments, which have their own dedicated global tables, for example all `*.page` files use a separate global table per URL request in NPL Web Server App.

Finally, `require` is slow and uses different search paths than NPL; while NPL.load is fast and honors precompiled code either in package zip file or in search paths defined in [[npl_packages]], and consistent on all platforms. 
