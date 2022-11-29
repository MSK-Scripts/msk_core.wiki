**This functions are serverside ONLY**

## MSK.RegisterCallback
Register Synchron Server Callback
```lua
-- '...' is as many values as you receive from the client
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