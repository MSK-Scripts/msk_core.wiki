This functions are for clientside **AND** serverside

## MSK.logging
Debug and Error Logs
```lua
MSK.logging(script, code, msg, msg2, msg3)
```
**Example**
```lua
MSK.logging('[msk_testing]', 'debug', 'Text 1', 'Text 2', 'Text 3')
MSK.logging('[msk_testing]', 'error', 'Text 1', 'Text 2', 'Text 3')
```

## MSK.GetRandomLetter
Generate a Random String 
```lua
MSK.GetRandomLetter(length)
```
**Example**
```lua
MSK.GetRandomLetter(3) -- abc
string.upper(MSK.GetRandomLetter(3)) -- ABC
```

## MSK.Table_Contains
Check if a value contains in a table
```lua
table = {'value_1', 'value_2'}

-- Check if one of the values contains in the table
local contains = MSK.Table_Contains(table, {'value_1', 'value_5'})

-- Check if the value contains in the table
local contains = MSK.Table_Contains(table, 'value_1')

if contains then
    -- true
else
    -- false
end
```