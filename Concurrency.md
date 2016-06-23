# Concurrency Model
This is an in-depth topic about NPL's concurrency model and design principles. It also compares it with other similar models in popular languages, like [erlang](erlang.org), [GO](https://golang.org/), [Scala(java)](http://www.scala-lang.org/), etc. 

## What is Concurrency?
The mental picture of all computer languages is to execute in sequential order. Concurrency is a language feature about writing code that runs concurrently.  Traditional way of doing this is via threads and locks, which is very troublesome to write. [The Actor Model](https://en.wikipedia.org/wiki/Actor_model), which was first proposed by Carl Hewitt in 1973, takes a different approach to concurrency, which should avoid the problems caused by threading and locking. 

There are many implementations of concurrency model in different languages, they differ both in performance under different use cases, and in the programmers' mental picture when writing concurrent code. 

> NPL uses a hybrid approach, which give you the ability to run tens of thousands of tasks in a single thread or across multiple threads. More importantly, you do not need to write any code to spawn a virtual process or write error-prone message loops.  In short, NPL is very fast, scalable and give programmers a mental picture that is close to neurons in the brain.

## Language Compare: The Mental Picture
We will compare concurrency model in several languages in terms of programmer's mental picture and implementation. 

### Erlang
In [erlang](erlang.org), one has to manually call `spawn` function to create a user-mode virtual process. So it is both fast and memory efficient to create millions of erlang processes in a single thread.
Erlang simulates `preemptive` scheduling among those processes by counting byte code executed. Erlang processes are currently scheduled on a reduction count basis as described [here](http://erlang.org/pipermail/erlang-questions/2001-April/003132.html) and [here](https://hamidreza-s.github.io/erlang/scheduling/real-time/preemptive/migration/2016/02/09/erlang-scheduler-details.html). One reduction is roughly equivalent to a function call. A process is allowed to run until it pauses to wait for input (a message from some other process) or until it has executed 1000 reductions. A process waiting for a message will be re-scheduled as soon as there
is something new in the message queue, or as soon as the receive timer (receive ... after Time -> ... end) expires. It will then be put last in the appropriate queue. Erlang has 4 scheduler queues (priorities): 'max', 'high', 'normal', and 'low'.

- Pros: In the viewpoint of programmers, erlang process is `preemptive`. Underneath it is not true `preemptive`, but as along as it does not call `C` functions, the scheduler is pretty accurate. 
- Cons: The programmers need to manually name, create and manage the process's message loop (such as when message queue grows too big). 

Comparison:
- Similarity: 
    - Both NPL and erlang copies messages when sending them
    - Both use user mode code to simulate processes, so that there is almost no limit to the total number of asynchronous entities created.
- Differences: 
    - Erlang is `preemptive`; NPL reply on the programmer to yield.
    - NPL use source code file name as the entity name, and it does not require the programmer to create and manually write the message loop. Thus the mental picture is `each NPL file has a hidden message loop`. 
    - Erlang does not give you explicit control over which real system thread your process is running (instead, it automatically does it for you). In NPL, each neuron file can be explicitly instanced on one or more system-level thread. 

### Go
To me, [GO](https://golang.org/)'s concurrency model is a wrapper of C/C++ threading model. Its syntax and library can greatly simply the code (if written in C/C++). It uses real system threads, so you can not have many concurrent jobs like erlang or NPL. 

Comparison:
- NPL can be written in the same fashion of GO, because it give you explicit control over real system-level thread.

### Scala
[Scala](http://www.scala-lang.org/) is a meta language over higher general purpose language like java. 
Scala is like a rewrite of Erlang in java. Its syntax is in object-oriented fashion with a mixture of Erlang's functional style. So please refer to erlang for comparision. However, Scala is not-preemptive as erlang, it also rely on the programmer to yield in its event based library. Therefore, the implementation of Scala or NPL have much in common than with erlang. 

### Final Words
- Unlike erlang, go, scala, NPL is a dynamic and weak type language. In NPL, it is faster to invoke C/C++ code, its byte code is as fast as most strongly typed languages. See [[NPLPerformance]] for details.


