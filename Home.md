**[STANDALONE]** Core functions for MSK Scripts

## Important
You can only use the Export **OR** the Import but Import Method is recommended.

The Import is already integraded in our Scripts, so you don't have to anything if you use a script from us.

## Export
You have to add this at the top of your clientside and serverside file
```lua
MSK = exports.msk_core:getCoreObject()
```

## Import
You can add the following to the fxmanifest.lua to get MSK
```lua
shared_script '@msk_core/import.lua'
```

## Functions
* [COMMON](https://github.com/MSK-Scripts/msk_core/wiki/Common) - *clientside **AND** serverside functions*
* [CLIENTSIDE](https://github.com/MSK-Scripts/msk_core/wiki/Clientside) - *clientside functions only*
* [SERVERSIDE](https://github.com/MSK-Scripts/msk_core/wiki/Serverside) - *serverside functions only*