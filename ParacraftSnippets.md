## Useful Code Snippets in Paracraft

### Run Command

```lua
GameLogic.RunCommand("/startserver");
```

> If you are inside a 3D world, one can call script using the `SpawnPoint` item.


### Create Win32 TitleBar
Sometimes, we need to hide the native win32 title bar and create our owner-draw title bar.

![image](https://cloud.githubusercontent.com/assets/94537/19351410/3f286224-918e-11e6-97d8-c2dbc06deb68.png)

The following mcml v1 code will do the job. see also [test code](https://github.com/NPLPackages/paracraft/blob/master/script/kids/3DMapSystemApp/mcml/test/test_window_title_bar.html)

```html
<pe:mcml>
<pe:container name="titleBar" alignment="_mt" style="width:0px;height:64px;background:url(Texture/alphadot.png)" >
    <div style="position:relative;float:left;margin:5px;">drag this title bar to move the native win32 window</div>
    <pe:container name="winButtons" alignment="_rt" style="position:relative;padding:5px;margin:5px;width:100px;background:url(Texture/whitedot.png)">
        <input type="button" name="toggleBtn" tooltip="press Z key to toggle" onclick="toggleTitleBar" value="ToggleTitle" class="button"/>
    </pe:container>
    <pe:hotkey name="2" hotkey="DIK_Z" onclick="toggleTitleBar" />
</pe:container>
<%
-- This line will allow the user to drag this container to move the window.
Page:FindControl("titleBar"):SetField("EnableClientTest", true);

function toggleTitleBar()
    local bShowTitle = ParaEngine.GetAttributeObject():GetField("ShowWindowTitleBar", true)
    ParaEngine.GetAttributeObject():SetField("ShowWindowTitleBar", not bShowTitle);
end
%>
</pe:mcml>
``` 