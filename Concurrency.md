# Concurrency Model
This is an in-depth topic about NPL's concurrency model and design principles. It also compares it with other similar models in popular languages, like [erlang](erlang.org), [GO](https://golang.org/), [Scala(java)](http://www.scala-lang.org/), etc. 

## What is Concurrency?
The mental picture of all computer languages is to execute in sequential order. Concurrency is a language feature about writing code that runs concurrently.  Traditional way of doing this is via threads and locks, which is very troublesome to write. [The Actor Model](https://en.wikipedia.org/wiki/Actor_model), which was first proposed by Carl Hewitt in 1973, takes a different approach to concurrency, which should avoid the problems caused by threading and locking. 

There are many implementations of concurrency model in different languages, they differ both in performance under different use cases, and in the programmers' mental picture when writing concurrent code. 

NPL uses a hybrid approach, which give you the ability to run tens of thousands of tasks in a single thread or across multiple threads. More importantly, you do not need to write any code to spawn a virtual process or write error-prone message loops.  In short, NPL is very fast, scalable and give programmers a mental picture that is close to neurons in the brain.

## Language Compare: The Mental Picture
We will compare concurrency model in several languages in terms of mental picture and implementation. 

### Erlang

