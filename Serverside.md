**This functions are serverside ONLY**

## MSK.RegisterCallback
Register Synchron Server Callback
```lua
MSK.RegisterCallback("Callback_Name", function(source, cb, ... --[[multiple values]])
    cb(...)
end)
```
**Example**

Look at [MSK.TriggerCallback](https://github.com/MSK-Scripts/msk_core/wiki/Clientside#msktriggercallback)
```lua
MSK.RegisterCallback("Callback_Name", function(source, cb, value1, value2)
    cb(value1, value2)
end)
```

## MSK.AddWebhook
Discord Webhook

An example can be found here *[msk_webhook is NOT required]*: https://github.com/MSK-Scripts/msk_webhook
```lua
MSK.AddWebhook(webhook, botColor, botName, botAvatar, title, description, fields, footer, time)
```

## MSK.Notification
```lua
MSK.Notification(source, text)
```
**Example**
```lua
MSK.Notification(source, 'This is a Notification')
```

## MSK.RegisterCommand
Register a Command with a few functions
```lua
MSK.RegisterCommand(name, groups, cb, console, framework, suggestion)
```

**Example**
```lua
MSK.RegisterCommand('testCommand', 'admin', cb, console, framework, suggestion)
MSK.RegisterCommand({'command1, command2', ...}, {'group1', 'group2', ...}, cb, console, framework, suggestion)
```

```lua
MSK.RegisterCommand('testCommand', 'admin', function(source, args, rawCommand)
    if not args.playerId then args.playerId = source end
    MSK.Notification(args.playerId, 'Command send successfully')
end, false --[[console]], false --[[framework]], {help = 'Just a Test Command', arguments = {
    {name = 'playerId', help = 'PlayerID', action = 'playerId', val = false},
}})

MSK.RegisterCommand('testCommand', 'admin', function(xPlayer, args, rawCommand)
    local targetPlayer = args.playerId
    MSK.Notification(targetPlayer.source, 'Command send successfully')
end, false --[[console]], true --[[framework]], {help = 'Just a Test Command', arguments = {
    {name = 'playerId', help = 'PlayerID', action = 'playerId', val = true},
}})
```

**Argument Action**
```lua
console = true -- Command can be executed in console
console = false -- Command can not be executed in console

framework = true -- Use xPlayer
framework = false -- Use source

action = false -- string or whatever
action = 'number' -- only number is allowed
action = 'playerId' -- only a playerId as a number is allowed

val = true -- arguments has to be used
val = false -- argument is optional but you have to set it as last argument
```