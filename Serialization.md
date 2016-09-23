## Serialization and Encoding and Logging

- Serialization: [script/ide/serialization.lua](https://github.com/NPLPackages/main/tree/master/script/ide/serialization.lua)
- Encoding: [script/ide/Encoding.lua](https://github.com/NPLPackages/main/tree/master/script/ide/Encoding.lua)
- Logging: [script/ide/log.lua](https://github.com/NPLPackages/main/tree/master/script/ide/log.lua)

### NPL/Lua Table Serialization
see `script/test/TestNPL.lua`

```lua
local o = {a=1, b="string"};

-- serialize to string
local str = commonlib.serialize_compact(o)
-- write string to log.txt
log(str); 
-- string to NPL table again
local o = NPL.LoadTableFromString(str);
-- echo to output any object to log.txt
echo(o); 
```

### Data Formatting
```lua
log(string.format("succeed: test case %.3f for %s\r\n", 1/3, "hello"));
-- format is faster than string.format, but only support limited place holder like %s and %d. 
log(format("succeed: test case %d for %s\r\n", 1, "hello"));
```

### Data Encoding

- Encoding: [script/ide/Encoding.lua](https://github.com/NPLPackages/main/tree/master/script/ide/Encoding.lua)

```lua
commonlib.echo(NPL.EncodeURLQuery("http://www.paraengine.com", {"name1", "value1", "name2", "中文",}))
```

### Logging

> `log.txt` may take a few seconds to be flushed to disk file.

- Logging: [script/ide/log.lua](https://github.com/NPLPackages/main/tree/master/script/ide/log.lua)

```lua
-- write formatted logs to log.txt
LOG.std(nil,"info", "sub_system_name", "some formated message: %s", "hello"); 
LOG.std(nil,"debug", "sub_system_name", {a=1, c="any table object"}); 
LOG.std(nil,"error", "sub_system_name", "error code here"); 
LOG.std(nil,"warn", "sub_system_name", "warning"); 
```

Log redirection and configurations:
It is also possible to redirect `log.txt` to different files on startup. see [[NPLCommandLine]]
```lua
NPL.load("(gl)script/ide/log.lua");
commonlib.log("hello %s \n", "paraengine")
commonlib.log({"anything"})
local fromPos = commonlib.log.GetLogPos()
log(fromPos.." babababa...\n");
local text = commonlib.log.GetLog(fromPos, nil)
log(tostring(text).." is retrieved\n")

commonlib.applog("hello paraengine"); --> ./log.txt --> 20090711 02:59:19|0|hello paraengine|script/shell_loop.lua:23: in function FunctionName|
commonlib.applog("hello %s", "paraengine") 

commonlib.servicelog("MyService", "hello paraengine"); --> ./MyService_20090711.log --> 2009-07-11 10:53:27|0|hello paraengine||
commonlib.servicelog("MyService", "hello %s", "paraengine");

-- set log properties before using the log
commonlib.servicelog.GetLogger("no_append"):SetLogFile("log/no_append.log")
commonlib.servicelog.GetLogger("no_append"):SetAppendMode(false);
commonlib.servicelog.GetLogger("no_append"):SetForceFlush(true);
commonlib.servicelog("no_append", "test");

-- This will change the default logger's file position at runtime.
commonlib.servicelog.GetLogger(""):SetLogFile("log/log_2016.5.19.txt");
```
