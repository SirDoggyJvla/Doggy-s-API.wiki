# Introduction
Different custom events are available and created by utilizing Starlit's library.

## Hooking
Adding a listener to a custom event is simple. For most events, this will be done this way:
```lua
local <customEventName> = require "DoggyEvents/<customEventName>"
<customEventName>.Event:addListener(yourFunction)
```

Some events have custom ways to hook, which is defined in their respective sections.

# Events
## LoadNewChunk
`LoadNewChunk`: Fires when a chunk gets loaded in for the first time.

**Parameters**

| Name | Type | Notes |
| --- | --- | --- |
| chunk | IsoChunk | Chunk which gets loaded in for the first time. |

## OnCreateSandboxOptions
`OnCreateSandboxOptions`: Fires whenever a sandbox option custom page gets created, usually whenever the game boots up. It allows you to hook onto the page to customize it visually, or modify it completely. 

It goes in pair with DoggyTools/CustomizeSandboxOptionPanel.

**Hooking**
You hook to a specific sandbox option page which is identified by its name, usually defined with a translation entry which defines your custom page. You can also hook to vanilla sandbox pages. In the example below, the sandbox option page retrieved will be the one of `Sandbox_yourSandboxOptionPage`.
```lua
local OnCreateSandboxOptions = require "DoggyEvents/OnCreateSandboxOptions"
OnCreateSandboxOptions.addListener(getText("Sandbox_yourSandboxOptionPage"),yourFunction)
```

**Parameters**

| Name | Type | Notes |
| --- | --- | --- |
| panel | SandboxOptionsScreenPanel | UI instance of the sandbox option panel. |

**Example**

With this event, you can for example modify the UI color, add new buttons or completely modify the UI to restructure it.
![Image showing how the OnCreateSandboxOptions custom event can be utilized to customize the UI of Sandbox Options.](https://raw.githubusercontent.com/SirDoggyJvla/Doggy-s-API/refs/heads/master/Images/example_sandbox_options.jpg)

## OnZombieVisual
`OnZombieVisual`: Fires once a zombie gets its visuals set.

**Parameters**

| Name | Type | Notes |
| --- | --- | --- |
| zombie | IsoZombie | Zombie getting its visuals set. |

## OnZombieRecycle
`OnZombieRecycle`: Fires when a zombie gets unloaded, aka recycled. Recycled because when a zombie unloads, its instance is not delete but is added to a pool of available instance to use for newly loaded zombies.

**Parameters**

| Name | Type | Notes |
| --- | --- | --- |
| zombie | IsoZombie | Zombie getting recycled. |


