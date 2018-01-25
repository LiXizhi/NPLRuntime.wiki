# NPL TCP Server
One can send or receive any custom messages on a NPL TCP connection. This is usually when the NPL client needs to communicate with a server with custom TCP protocol like google protocol buffer. Or one wants to write a server that is able to handle requests in custom TCP protocol rather than the default NPL protocol. Please note, the default NPL protocol is always recommended when communicating between two NPL nodes. We can dynamically switch between three protocols on the same TCP connections, namely NPL, WebSocket and custom TCP. This section is mainly about writing custom TCP client/server applications. 

### Writing Custom TCP server
- Registering a npl file to receive custom TCP message 
```lua
-- -30 is a predefined file id for web socket
NPL.AddPublicFile("script/network/tcp_server.lua", -30);
-- a server that listen on 8099 for all IP addresses
NPL.StartNetServer("0.0.0.0", 8099);
```

- Receiving message
```lua
--script/network/tcp_server.lua
local function activate()
    if(msg and msg.nid)then
        local user_id = msg.nid; -- user id
        local binary_data = msg[1];
        echo("partial data received:"..binary_data);
    end
end
NPL.this(activate)
```

- Sending message from server to client
```lua
-- nid is the user id
NPL.activate(string.format("%s:tcp",nid), "any binary \0 data here"); 
```

### Writing Custom TCP Client
```lua
-- this only needs to called once to name a remote TCP server
local server_nid = "myserver01";
NPL.AddNPLRuntimeAddress({host="127.0.0.1", port="8099", nid=server_nid})

-- the first message may be lost when establishing a connection.
NPL.activate(string.format("%s:tcp",server_nid), "any binary \0 data here"); 
```

