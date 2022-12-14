**This functions are serverside ONLY**

## MSK.RegisterCallback
Register Synchron Server Callback
```lua
MSK.RegisterCallback("Callback_Name", function(source, cb, value1, value2, ...)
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
MSK.RegisterCommand(name, groups, cb, console, suggestion)
```

***Argument Action***
```lua
action = false -- string or whatever
action = 'number' -- only number is allowed
action = 'playerId' -- only a playerId as a number is allowed
```

***Example***
```lua
MSK.RegisterCommand('testCommand', 'admin', cb, console, suggestion)
MSK.RegisterCommand({'command1, command2', ...}, {'group1', 'group2', ...}, cb, console, suggestion)

MSK.RegisterCommand('testCommand', 'admin', function(source, args, rawCommand)
    if not args.playerId then args.playerId = source end
    MSK.Notification(args.playerId, 'Command send successfully')
end, false, {help = 'Just a Test Command', arguments = {
    {name = 'playerId', help = 'PlayerID', action = 'playerId', val = false},
}})
```