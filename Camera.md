## Camera
ParaEngine has build-in C++ support for a very versatile camera object, called AutoCamera. 
AutoCamera is the default camera used when you are inside a 3d world. 

It can be configured in various ways to handle most key/mouse input for you, as well as controlling the biped object that it is focusing on. 

To get or set current camera's attributes, one can use following code. Use Object Browser in NPL Code Wiki to see all of its attributes. Camera is a child of Scene object. 
```lua
local attr = ParaCamera.GetAttributeObject()
```

### Control Everything In Your Own Code
In most cases, we can focus the camera to a Biped player object in the scene to control the motion of the player directly. Trust me, writing a robust and smooth player camera controller is difficult, at least 3000 lines of code. 
If you really want to handle everything yourself, there is an option. Create a dummy invisible object to let the camera to focus to. And then set `IsControlledExternally` property to true for the dummy object. 

```lua
your_dummy_obj:SetField("IsControlledExternally", true)
```

This way, the auto camera will not try to control the focused dummy object any more. And it is up to you to control the player, such as using `WASD` or arrow keys for movement and mouse to rotate its facing, etc. 


