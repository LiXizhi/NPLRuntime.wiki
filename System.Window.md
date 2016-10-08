## 2D GUI Windows

A `System.Windows.Window` is the primary container for 2D GUI. There are multiple ways to create windows. 
The most common way is to use `mcml` markup language. The programing model is like writing `HTML/js` web page. 

### Quick Sample

First you need to create a html file, such as  `source/HelloWorldMCML/mcml_window.html`.

```html
<pe:mcml>
<script refresh="false" type="text/npl" src="mcml_window.lua"><![CDATA[
    function OnClickOK()
        local content = Page:GetValue("content") or "";
        _guihelper.MessageBox("你输入的是:"..content);
    end
]]></script>
<div style="color:#33ff33;background-color:#808080">
    <div style="margin:10px;">
        Hello World from HTML page!
    </div>
    <div style="margin:10px;">
        <input type="text" name="content" style="width:200px;height:25px;" />
        <input type="button" name="ok" value="确定" onclick="OnClickOK"/>
    </div>
</div>
</pe:mcml>
```

To create and show the window using the html file, we simply do following code. 
```lua
	NPL.load("(gl)script/ide/System/Windows/Window.lua");
	local Window = commonlib.gettable("System.Windows.Window")
	local window = Window:new();
	window:Show({
		url="source/HelloWorldMCML/mcml_window.html", 
		alignment="_lt", left = 300, top = 100, width = 300, height = 400,
	});
```


### Window Alignment

Notice the alignment parameter specify the relative position to its parent or the native screen window.
```
		* @param alignment: can be one of the following strings or nil or left out entirely: 
		*	- "_lt" align to left top of the screen
		*	- "_lb" align to left bottom of the screen
		*	- "_ct" align to center of the screen
		*	- "_ctt": align to center top of the screen
		*	- "_ctb": align to center bottom of the screen
		*	- "_ctl": align to center left of the screen
		*	- "_ctr": align to center right of the screen
		*	- "_rt" align to right top of the screen
		*	- "_rb" align to right bottom of the screen
		*	- "_mt": align to middle top
		*	- "_ml": align to middle left
		*	- "_mr": align to middle right
		*	- "_mb": align to middle bottom
		*	- "_fi": align to left top and right bottom. This is like fill in the parent window.
		*
		*	the layout is given below:
		*	_lt _mt _rt	
		*	_ml _ct _mr 
		*	_lb _mb _rb 
```

`left, top, width, height` have different meanings for different alignment type. 
For example, `alignment="_ct", left = 0, top = -100, width = 300, height = 400` will display window at center. 

### Two Implementations


