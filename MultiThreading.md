Multi-Threading
----------------------
In NPL, multi-threading is handled in the same way as networking communication. 
In other words, activating scripts in other local threads is virtually the same as calling scripts running on another computer. You simply communicate with remote script file with the `NPL.activate` in the same way for both local threads and remote computers. The only difference is that the target script url is different. 

For example, to activate a script on local thread `A`, one can use 
```
NPL.activate("(A)helloworld.lua", {});
```

To activate the script in a remote computer `B`'s `C` thread, one can use
```
NPL.activate("B:(C)helloworld.lua", {});
```

For more information, please see [[file activation|ActivationFile]]


## Other Options
By design, threading should be avoided to simply software design and debugging. 
In addition to real threads, it is usually preferred to use architecture to avoid using thread at all. 
* Timer/callbacks/events/signals are good candidates for asynchronous tasks. Using `NPL.activate`, it even allows you to switch implementation without changing any code; so that you can boost performance or debug code in a single thread. 
* Coroutine is a lua language feature, which is also supported by NPL. In short, it uses a single thread to simulate multiple virtual threads, thus allowing you to share all data in the same thread without using locks, but still giving the developer to `yield` CPU resource to other virtual threads at any time. The interactive debugging module in NPL is implemented with coroutines. please see `script/ide/Debugger/IPCDebugger.lua` for details.
