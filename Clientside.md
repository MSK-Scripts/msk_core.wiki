**This functions are clientside ONLY**

## MSK.TriggerCallback
Trigger Synchron Server Callback
```lua
-- '...' is as many values as you want to send to the server
local data, data2 = MSK.TriggerCallback("Callback_Name", value1, value2, ...)
```
**Example**
```lua
local value1 = 'Test'
local value2 = 'Test2'

local test1, test2 = MSK.TriggerCallback("Callback_Name", value1, value2)
print(test1, test2) -- Output: Test, Test2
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
Show a Noticiation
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

## MSK.CreateBlip
Create a Blip for Area, Coord, Entity and Radius
```lua
MSK.CreateBlip(action, coords, value)
```
**Example**
```lua
local location = vector3(-2166.8, 2862.75, 32.81)

CreateThread(function()
    MSK.CreateBlip('area', location, {width = 3, height = 3})

    MSK.CreateBlip('coord', location, {id = 238, scale = 0.8, color = 26, label = 'Example Blip'})

    MSK.CreateBlip('entity', nil, {entity = entity, friendly = true})

    MSK.CreateBlip('radius', location, {radius = 10})
end)
```