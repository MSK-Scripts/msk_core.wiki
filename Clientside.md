**This functions are clientside ONLY**

## MSK.TriggerCallback
Trigger Synchron Server Callback
```lua
local data = MSK.TriggerCallback("Callback_Name", ... --[[multiple values]])
```
**Example**

Look at [MSK.RegisterCallback](https://github.com/MSK-Scripts/msk_core/wiki/Serverside#mskregistercallback)
```lua
local value1, value2  = 'Test', 'Test2'
local data, data2 = MSK.TriggerCallback("Callback_Name", value1, value2)
print(data, data2) -- Output: 'Test', 'Test2'
```

## MSK.AddTimeout
Add and Delete a timeout
```lua
-- Add a timeout
timeout = MSK.AddTimeout(miliseconds, function()
    -- waits miliseconds time // asyncron
end)
```

## MSK.DelTimeout
```lua
-- Delete the timeout
MSK.DelTimeout(timeout)
```

## MSK.Notification
Show a Notification
```lua
MSK.Notification(text)
```
**Example**
```lua
MSK.Notification('This is a Notification')
```

## MSK.HelpNotification
Show a Help Notification
```lua
MSK.HelpNotification(text)
```
**Example**
```lua
MSK.HelpNotification('Press ~g~E~s~ to open')
```

## MSK.AdvancedNotification
Show a Picture Notification
```lua
-- flash and iconType are optional
MSK.AdvancedNotification(text, title, subtitle, icon, flash, icontype)
```
**Example**
```lua
MSK.AdvancedNotification('This is a Notification', 'Title', 'Subtitle', 'CHAR_HUMANDEFAULT', true, 1)
```

## MSK.Draw3DText
Draw a 3D Text *(size and font is optional)*
```lua
MSK.Draw3DText(location, text, size, font)
```
**Example**
```lua
local location = GetEntityCoords(PlayerPedId())
MSK.Draw3DText(location, 'This is the Label Text', 1, 0)
MSK.Draw3DText(location, 'This is the Label Text')
```

## MSK.HasItem
Checks if you have the item in your inventory *(only for ESX or QBCore)*
```lua
MSK.HasItem(itemName)
```
**Example**
```lua
local hasItem = MSK.HasItem('bread') -- returns: name, label, count
```