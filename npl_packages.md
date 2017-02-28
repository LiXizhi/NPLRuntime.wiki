# NPL Packages

NPL Packages are equivalent to search paths, which I will explain later. 
It provides a way to release your software module to be used by someone else at development time.

## How To Load a Package
Any developer who wants to use other people's modules need to call something like:
```lua
NPL.load("npl_packages/some_test_module/")
```
The trick is to end with `/` in file name. What this function does is actually find the package folder
in a number of possible locations (see next section), and then add it to the global search path.
By default, when NPL starts, it will always try to load the official 'npl_packages/main/' package. 
So you do not need to call `NPL.load("npl_packages/main/")` in order to use the rich set of open source NPL libraries.

Another way is to load via command line, such as below. See [[NPLCommandLine]]
```
npl loadpackage="npl_packages/paracraft/" dev="/"
```

## How NPL Locate Packages
NPL locates package folder given by its relative path in following order:
* search in current working directory
* search in current executable directory
* search recursively for 5 parent directories of the executable directory.

For example, suppose:
* your current working directory is `/home/myapp/`, 
* and your executable directory is `/opt/NPLRuntime/redist/bin64/`, 

then `NPL.load("npl_packages/main/")` will search following directories until one exists and add it to the search path.
* /home/myapp/npl_packages/main/
* /opt/NPLRuntime/redist/bin64/npl_packages/main/
* /opt/NPLRuntime/redist/npl_packages/main/
* /opt/NPLRuntime/npl_packages/main/
* /opt/npl_packages/main/
* /npl_packages/main/

### What Happened After Loading A Package
The short answer is `nothing happens`, because loading a package only add its folder to the global search path. 
You still need to load any module files in the package folder with `NPL.load`.
For example, support you have `NPL.load("npl_packages/test/")` successfully loaded at '/home/myapp/npl_packages/test/' 
and there is module file at `/home/myapp/npl_packages/test/script/any_module_folder/test.lua`
Then you can load it with relative file path. `NPL.load("script/any_module_folder/test.lua")`
However, if there is a file at your working directory such as `/home/myapp/script/any_module_folder/test.lua`, this file will be loaded rather than the one in the global search path. 

### File Search Order
Files in current working directory are always searched first (including those in zipped archive files) before we resolve to global search path. Moreover, search path added last is actually searched first.
There is one exception, if NPL is run with dev directory in its command line `dev="dev_folder"`, NPL packages in `dev_folder` are loaded before zipped archive files. This allows one to use the latest source code during development.

For example: 
```lua
NPL.load("npl_packages/A/")
NPL.load("npl_packages/B/")
NPL.load("test.lua");
```
`test.lua` is searched first in current working directory and any loaded archive (zip, pkg) file. 
If not exist, it will search in `npl_packages/B/` and then in `npl_packages/A/`. 

### Usage

#### For package developers: 
> NPL packages are mostly used at development time by other developers (not end users). 

i.e. If you want other developers' to use your code, you can upload your working directory to git, so that other developers can clone your project to their `npl_packages/[your module name]`. Package can include not only source code, but also binary asset files, like images, textures, sound, 3d models, etc.

#### For other developers: 
> Other developers should merge all used npl_packages to working directory, before releasing their software. 

i.e. It is the developer's job to resolve dependencies, in case multiple versions of the same file exist among used npl_packages. At release time, it is recommended NOT to redistribute the npl_package folder, but copy/merge the content in them to the working directory, pre-compile all source code and package code and/or assets in one or multiple archive files. 
Please see the [[DeployGuide]] for details.

## Where To Find NPL Packages
Each repository under [NPLPackages](https://github.com/NPLPackages/) is a valid npl_package managed by the community.
> Click [here](https://github.com/LiXizhi/NPLRuntime/wiki/npl_packages) for more details on NPL packages.

If one want to upload their own package here, please make an [issue here](https://github.com/NPLPackages/NPLPackages/issues), and provide links to its code.

## How To Install A Package
Simply create a folder under your development's working directory, create a sub folder called `npl_packages`.
And then run git clone from there. Like this:
```
cd npl_packages
git clone https://github.com/NPLPackages/main.git
```

See also [paracraft package](https://github.com/NPLPackages/paracraft/wiki) for another example.

## File-based Modules
File-based modules use the containing source code filename to store exported object. So programmers do not need to explicitly specify object namespace in code, this solves several issues:
- code written in this style is independent of its containing file location. 
- code looks more isolated.
- multiple versions of the same code can coexist.

> One not-so-convenient thing is that the user must explicitly load every referenced external modules written in this way in every file. This is the primary reason why the common NPL library are NOT written in this way. 

### Defining file-based module
There are three ways to define a file-based module. Suppose, you have a file called `A.npl` and you want to export some object from it. 
- One way is to call `NPL.export` when file is loaded. 
```lua
-- this is A.npl file
local A = {};
NPL.export(A);

function A.print(s)
  echo(s);
end
```

Following is a better and recommended way, which works with cyclic dependencies. See `Module Cyclic Reference` section for details.
```lua
-- this is A.npl file
local A = NPL.export();
function A.print(s)
  echo(s);
end
```

- Another way is simply return the object to be associated with the current file at the last line of code, like below.
This is also a lua-compatible way. It does not work when there are cyclic dependencies.
```lua
-- this is A.npl file
local A = {};
return A;
```

- finally, there is an advanced manual way to simply add to the `_file_mod_` table.
```lua
-- this is A.npl file
local A = {};
_file_mod_[NPL.filename():gsub("([^/]*$)", "").."A.npl"] = A;
```

As you can see, file-based module simply automatically stores the mapping from the module's full filename to its exported object in a hidden global table. If one changes the filename or file location, the mapping key also changes. This is why you can load multiple versions of the same module and let the user to choose which one to use in a given source file. 

#### Module Cyclic Reference
When you write file modules that depends on each file, there are cyclic dependencies. One workaround is to modify the default exported object, which is always an empty table, instead of creating a local table. See below. We have two files A and B that reference each other. 
```lua
-- A.lua
local B = NPL.load("./B.lua")
local A = NPL.export();
function A.print(s)
  B.print(s)
end
``` 

```lua
-- B.lua
local A = NPL.load("./A.lua")
local B = NPL.export();
function B.print(s)
  echo(s..type(A));
end
``` 

> `NPL.export()` is the core of file module system in NPL, it will return the default empty table representing the current file. This is the same way as how `commonlib.gettable()` solve cyclic dependency.

#### Modules with Object Oriented Class Inheritance
The following shows an example of two class table with inheritance, and also cyclic dependency.
```lua
-- base_class.lua
local derived_class = NPL.load("./derived_class.lua")
local base_class = commonlib.inherit(nil, NPL.export());
function base_class:ctor()
   derived_class:cyclic_dependency_test();
end
``` 

```lua
-- derived_class.lua
local base_class = NPL.load("./base_class.lua")
local B = commonlib.inherit(base_class, NPL.export());
function B:ctor()
end
function B:cyclic_dependency_test()
end
``` 

### Loading file-based module
To import a file-based module, one calls `NPL.load(filename)`. `NPL.load` is a versatile function which can load either standard source files or file-based modules and return the exported module object. 

> To make the code lua-compatible, `require` function is replaced by `NPL.load`.

Every file who wants to use an external module must explicitly import (load or get) the module by its filename. This could be pretty inefficient if you have lots of files, each using lots of modules, but we have designed several ways to make importing module easy. 

- If the module is a top-level module defined in following locations, We can import it with `NPL.load([modname])`. `modname` must not contain `/ or \\`. 
  - `npl_mod/[modname]/[modname].npl|lua`
  - `npl_packages/[modname]/npl_mod/[modname]/[modname].npl|lua`  (Mostly for developers)
- If the module can be found by a relative path, we can load by relative path, such as `NPL.load("./subfolder/localmodule.lua")`
- If a module is loaded from another module defined in the same `npl_mod/[modname]` folder, we can load the module using relative to `npl_mod/[modname]` path, such as `NPL.load("/lib/submodule.lua")`

> Filenames prefixed with `(gl)` are always treated as a global full path, and none of above rules are applied.  

### Buddle and Release File-Modules as NPL package
Modules and packages in NPL are two different concepts. NPL Package can be used to redistribute or install file based modules. 

You can redistribute your mod file as below and upload to github.
```
./npl_mod/[modname]/[modname].lua
```

> TODO: provide an example mod project link on github.

## How to Contribute
It is NOT advised to modify or add files in the ./npl_packages folder, instead create a similar directory structure in your project's development directory if you want to add or modify package source code. If you do want to contribute to any npl packages, please fork it on github and send pull requests to its author on github.

For example, if you want to modify or add a file like `./npl_packages/main/.../ABC.lua`
Instead of modify it in the npl package folder, you simply create a file at the root development folder with the same directory structure like this `./.../ABC.lua`. At runtime, your version of file will be loaded instead of the one in npl package folder. 

When your code is mature, you may consider fork the given npl_package in another place, and merge your changed files and send the author a pull request. If the author responds fast, he or she may accept your changes and you can later get rid of your changed files in your original project. 
