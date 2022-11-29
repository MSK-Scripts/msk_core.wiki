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

## MSK.HelpNotification
Show a Help Notification
```lua
MSK.HelpNotification(text)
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