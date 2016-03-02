What is NPL?
------------------
NPL is short for neural parallel language.  
* NPL is an open source collection of libraries based on C/C++ and Lua.
* NPL provides essential functionality for building 3D/2D/Networking applications.
* NPL is a single language solution for advanced and interactive GUI, complex opengl/DirectX 3D graphics, scalable webserver and distributed software frameworks. It is cross-platform, high performance, extensible and debuggable.
* NPL is a language system initially designed to operate like the brain. Nodes and connections are ubiquitous; threading and networking logics are hidden from developers.

## Facts You Should Know
* NPL runtime is written in C/C++. It can utilize the [luajit](http://luajit.org/) compiler, which dynamically compiles script/byte code into native machine code, thus it can approach native C/C++ performance with some caveats. 
* NPL runtime native API is a rich collection of C/C++ functions that is callable from NPL script. It includes networking, graphics, io, audio, assets management, and core NPL/ParaEngine infrastructure. [NPL Reference](https://codedocs.xyz/LiXizhi/NPLRuntime) contains its full documentation. However, 99% of time, we never use native API directly in NPL script.  
* Instead, we use NPL libraries, which are pure NPL/lua script files, distributed open sourced or in a zip/pkg file. Over 1 million lines of fully-documented NPL script code are available for use. Try to search in the repository of NPL source code, before writing your own.
* Because NPL is written in C/C++, it is cross-platform, extensible and easy to integrate with other thirty-party tools. For examples, NPLRuntime is distributed with following built in plugins: [bullet](http://bulletphysics.org/)(a robust 3d physics engine), [mono](http://www.mono-project.com/)(C# scripting module with NPL API), [mysql](https://www.mysql.com/)/[sqlite](https://www.sqlite.org/)(database engine), [libcurl](https://curl.haxx.se/)(a robust http/ssh client). 

## What It Can Do?



## Background
NPL prototype was designed in 2004, which was then called 'parallel oriented language'. In 2005, it was implemented together with ParaEngine, a distributed 3d computer game engine. 

Click the links, if you like to read the old history:
* [NPL prototype doc in 2005](https://github.com/LiXizhi/lixizhi.github.io/blob/master/downloads/2.0.ParaEngine.and.NPL.doc)
* [A thesis on NPL/ParaEngine in 2005](https://github.com/LiXizhi/lixizhi.github.io/blob/master/downloads/DisGameEngineThesis.pdf) 
* [A book on ParaEngine in 2006](https://github.com/LiXizhi/lixizhi.github.io/blob/master/downloads/DisGameEngineVol1_review.pdf)

