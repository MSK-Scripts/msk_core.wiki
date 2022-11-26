**This functions are clientside ONLY**

## MSK.TriggerCallback
Trigger Syncron Server Callback
```lua
local data, data2 = MSK.TriggerCallback("Callback_Name", value1, value2, ...)
```

## MSK.AddTimeout
Add and Delete a timeout
```lua
-- Add a timeout
timeout = MSK.AddTimeout(miliseconds, function()
    -- waits miliseconds time // asyncron
end)

-- Delete the timeout
MSK.DelTimeout(timeout)
```