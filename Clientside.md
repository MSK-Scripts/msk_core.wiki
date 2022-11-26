**This functions are clientside ONLY**

## MSK.TriggerCallback
Trigger Syncron Server Callback
```lua
local data, data2 = MSK.TriggerCallback("Callback_Name", value1, value2, ...)

-- example
local value1 = 'Test'
local value2 = 'Test2'
local test1, test2 = MSK.TriggerCallback('msk_handcuffs:getCuffStatus', value1, value2)
print(test1, test2) -- Output: Test, Test2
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