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

### Package Dependencies
Files in current working directory are always searched first (including those in zipped archive files) before we resolve to global search path. Moreover, search path added last is actually searched first.
For example: 
```lua
NPL.load("npl_packages/A/")
NPL.load("npl_packages/B/")
NPL.load("test.lua");
```
`test.lua` is searched first in current working directory and any loaded archive (zip, pkg) file. 
If not exist, it will search in `npl_packages/B/` and then in `npl_packages/A/`. 

### Usage
NPL packages are mostly meant to be used at development time. 

