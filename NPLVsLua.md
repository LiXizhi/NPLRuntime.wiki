## NPL vs Lua
NPL runtime state can run on top of three compiler framework simultaneously: 
- Lua/Luajit compiler
- C/C++
- Mono/C# compiler
Which means that you can write code with all NPL API and framework features in either of the above three compiler, and these code can communicate with one another with `NPL.activate`.  Please see [[NPL Architecture|NPLArchitecture]] for details. 
Code targeting C/C++ should be pre-compiled. The other two can be compiled on the fly. 

All NPL common libraries is written in lua-compatible syntax.

