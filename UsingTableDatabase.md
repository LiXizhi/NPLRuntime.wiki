# Table Database
`Table database` is implemented in NPL and is the default and recommended database engine. It can be used without any external dependency or configuration. 

## Introduction to Table Database
A schema-less, server-less, NoSQL database able to process big data in multiple NPL threads, with extremly intuitive table-like API, 
automatic indexing and extremely fast searching, keeping data and algorithm in one system *just like how the human brain works*.

## Local Storage API vs Full-Featured Database Solution 
The raw table database has no configuration file. Please regard the raw table database as a local storage API provided by NPL, rather than a full-featured database solution. However its performance is good enough to be used as the database engine for medium sized projects. You need to write application-level code to have something like authentication, and data replication/hashing on multiple computers, etc. However, in future, some of these functions may be provided as additional libraries on top of the raw table database to provide enterprise level database solution that runs on multiple nodes.  

## Performance
Following is tested on my Intel-i7-3GHZ CPU. See [test folder](https://github.com/NPLPackages/main/blob/master/script/ide/System/Database/test/test_TableDatabase.lua) for test source code.

### Run With Conservative Mode
Averaged value from 10000 operations:

* Random inserts: `6329 query/s`
   * i.e. start next operation immediately, without waiting for the first one to return.
* Random select with auto-index: `7407 query/s`
   * i.e. same as above, but with findOne operation
* Randomly mixing CRUD operations: `6451 query/s`
   * i.e. same as above, but randomly calling Create/Read/Update/Delete (CRUD) on the same auto-indexed table.
* Round trip latency: `11ms` or 85 query/s
   * i.e. Round strip means start next operation after previous one is returned. This is latency test.

### Run With Aggressive Mode
One can also use in-memory journal file or ignore OS disk write feedback to further increase DB throughput by 30-100% percent.
See `Store.lua` for details. By default, this feature is off.

Code Examples:
```lua
	NPL.load("(gl)script/ide/System/Database/TableDatabase.lua");
	local TableDatabase = commonlib.gettable("System.Database.TableDatabase");
	-- this will start both db client and db server if not.
	local db = TableDatabase:new():connect("temp/mydatabase/", function() end);
	
	-- Note: `db.User` will automatically create the `User` collection table if not.
	-- clear all data
	db.User:makeEmpty({}, function(err, count) end);
	-- add record
	local user = db.User:new({name="LXZ", password="123"});
	user:save(function(err, data)  echo(data) end);
	-- implicit update record
	local user = db.User:new({name="LXZ", password="1", email="lixizhi@yeah.net"});
	user:save(function(err, data)  echo(data) end);
	-- insert another one
	db.User:insertOne({name="LXZ2", password="123", email="lixizhi@yeah.net"}, function(err, data)  echo(data) 	end)
	-- update one
	db.User:updateOne({name="LXZ2",}, {name="LXZ2", password="2"}, function(err, data)  echo(data) end)
	-- add some new field
	db.User:updateOne({name="LXZ2", some_new_field="new"}, function(err, data)  echo(data) end)
	-- force flush to disk, otherwise the db IO thread will do this at fixed interval
    db.User:flush({}, function(err, bFlushed) echo("flushed: "..tostring(bFlushed)) end);
	-- select one, this will automatically create `name` index
	db.User:findOne({name="LXZ"}, function(err, user) echo(user);	end)
	-- search on non-indexed rows
	db.User:find({password="2"}, function(err, rows) echo(rows); end);
	-- find all rows with custom timeout 1 second
	db.User:find({}, function(err, rows) echo(rows); end, 1000);
	-- remove item
	db.User:deleteOne({name="LXZ2"}, function(err, count) echo(count);	end);
	-- wait flush may take up to 3 seconds
	db.User:waitflush({}, function(err, data) echo({data, "data is flushed"}) end);
	-- find all rows
	db.User:find({}, function(err, rows) echo(rows); end);
	-- set cache to 2000KB, turn synchronous IO off, and use in-memory journal and 
	db.User:exec({CacheSize=-2000, IgnoreOSCrash=true, IgnoreAppCrash=true}, function(err, data) end);
	-- run sql command 
	db.User:exec("PRAGMA synchronous = ON", function(err, data) echo("mode changed") end);
	-- run select command from Collection 
	db.User:exec("Select * from Collection", function(err, rows) echo(rows) end);
```

## Why A New Database System?
Current SQL/NoSQL implementation can not satisfy following requirements at the same time.
* Keeping data close to computation, much like our brain. 
* Store arbitrary data without schema. 
* Automatic indexing based on query usage.
* Provide both blocking/non-blocking API.
* Multithreaded architecture without using network connections for maximum local performance.
* Capable of storing hundreds of Giga Bytes of data locally.
* Native document storage format for NPL tables. 
* Super easy client API just like manipulating standard NPL/lua tables.
* Easy to setup and deploy with NPL runtime.
* No server configuration, calling client API will automatically start the server on first use. 

## About Transactions
Each `write/insert` operation is by default a write command (virtual transaction). 
We will periodically (default is 3 seconds, see `Store.AutoFlushInterval`) flush all queued commands into disk. 
Everything during these period will either succeed or fail. 
If you are worried about data lose, you can manually invoke `flush` command, however doing so 
will greatly compromise performance. Please note `flush` command will affect the overall throughput of the entire DB system.
In general, you can only get about `20-100` flush(real transactions) per second. Without enforcing transaction on each command, you 
can easily get a throughput of `6000` write commands per second (i.e. could be `100 times` faster). 

> There is one solution to get both high throughput and transaction.

The following solution give you ACID of a single command. After issuing a really important group of commands, and you want to ensure that these commands are actually successful like a transaction, the client can issue a `waitflush` command to check if the previous commands are successful. Please note that `waitflush` command may take up to 3 seconds or `Store.AutoFlushInterval` to return. You can make all calls asynchronous, so 99.99% times user get a fast feed back, but there is a very low chance that user may be informed of failure after 3 seconds. On client side, you may also need to prevent user to issue next transaction in 3 seconds,
In most cases, users do not click mouse that quick, so this hidden logic goes barely noticed.

The limitation of the above approach is that you can only know whether a group of commands has been successfully flushed to disk, but you can not rollback your changes, nor can you know which commands fail and which are successful in case of multiple commands.  

## Opinion on Software Achitecture
Like the brain, we recommend that each computer manages its own chunk of data. 
As modern computers are having more computing cores, it is possible for a single (virtual) machine 
to manage 100-500GB of data locally or 1000 requests per second. Using a local database engine is the best choice 
in such situation for both performance and ease of deployment. 

To scale up to even more data and requests, we devide data with machines and use higher level
programming logics for communications. In this way, we control all the logics with our own code, 
rather than using general-purpose solutions like memcached, MangoDB(NoSQL), or SQLServer, etc. 

## Implementation Details
* Each data table(collections of data) is stored in a single sqlite database file.
* Each database file contains a indexed mapping from object-id to object-table(document). 
* Each database file contains a schema table telling additional index keys used. 
* Each database file contains a key to object-id table for each custom index key. 
* All DB IO operations are performaned in a single dedicated NPL thread. 

The above general idea can also be found in commercial database engine like [CortexDB](http://cortex-ag.com/), see below.
![tabledb](https://cloud.githubusercontent.com/assets/94537/15766809/45a99964-2975-11e6-8e02-0ee797b1d4ce.png)


## User Guide

### Auto Key Index
By default, when you are inserting records into the database, it will have only one internal unique key called `_id`.
When you issue a `findOne` command on a given field, such as `name`. The database will add a new unique-key called `name`, and rebuild the index table for all existing records. In case, there are duplicated keys in existing records, only the first one is used. 

When there is already a unqiue-key on `name`, any subsequent insertOne command will actually be turned to updateOne commands automatically if any of unique-keys has matching record in the database.

In the following example, only one record is inserted and updated in the database.
```lua
    NPL.load("(gl)script/ide/System/Database/TableDatabase.lua");
    local TableDatabase = commonlib.gettable("System.Database.TableDatabase");
    -- this will start both db client and db server if not.
    local db = TableDatabase:new():connect("temp/mydatabase/", function() end);

    -- Note: `db.User` will automatically create the `User` collection table if not.
    -- clear all data
    db.User:makeEmpty({}, function(err, count) end);
    -- insert  one
    db.User:insertOne({name="LXZ2", password="123", email="firstone"}, function(err, data)  echo(data)  end)
    -- this will auto-add  unique-index on `name` field
    db.User:findOne({name="LXZ2"}, function(err, user) echo(user);   end)
    -- insert recording with unique name again.
    -- Since there is already a unique key, it will actually turn insert into update command
    db.User:insertOne({name="LXZ2", email="insert duplicate with same key"}, function(err, data)  echo(data)  end)
    -- let's fetch again, this will only give one record with updated email="firstone"
    db.User:find({name="LXZ2"}, function(err, user) echo(user);   end)
```

In table database, the programmer should be very careful, not to call `findOne` with field that is not unique. Instead one should use `find` command to get records with non-unique keys. In case, you make a mistake during development, please use `DB manager` in NPL code wiki to remove any unique-index that you accidentally create. 

In short, once a unique key-index is created, it guarantee no future duplicate records can be inserted with the same key, even you call `insertOne`.