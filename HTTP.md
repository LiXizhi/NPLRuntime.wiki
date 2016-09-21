## HTTP request

- http url request: [script/ide/System/os/GetUrl.lua](https://github.com/NPLPackages/main/tree/master/script/ide/System/os/GetUrl.lua)


```lua
NPL.load("(gl)script/ide/System/os/GetUrl.lua");
-- get headers only with "-I" option. 
System.os.GetUrl("https://github.com/LiXizhi/HourOfCode/archive/master.zip", function(err, msg, data)  echo(msg) end, "-I");
System.os.GetUrl("https://github.com/LiXizhi/HourOfCode/archive/master.zip", echo);
System.os.GetUrl({url = string, json = true, form = {key=value, } }, function(err, msg, data)		echo(data)	end);
```
