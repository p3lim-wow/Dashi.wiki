In each example `namespace` refers to the 2nd value of the addon vararg, e.g:

```lua
local _, namespace = ...
```

***

### namespace:IsRetail() ![](https://img.shields.io/badge/function-blue)

Checks if the current client is running the "retail" version.

***

### namespace:IsVanilla() ![](https://img.shields.io/badge/function-blue)

Checks if the current client vanilla.

***

### namespace:IsBurningCrusade() ![](https://img.shields.io/badge/function-blue)

Checks if the current client is tbc.

***

### namespace:IsWrath() ![](https://img.shields.io/badge/function-blue)

Checks if the current client is wrath.

***

### namespace:IsCataclysm() ![](https://img.shields.io/badge/function-blue)

Checks if the current client is cataclysm.

***

### namespace:IsMists() ![](https://img.shields.io/badge/function-blue)

Checks if the current client is mists.

***

### namespace:IsClassic() ![](https://img.shields.io/badge/function-blue)

Alias for the latest classic version method from the above.

***

### namespace:IsForever() ![](https://img.shields.io/badge/function-blue)

Checks if the current client is forever.

***

### namespace:HasVersion(_interfaceVersion_) ![](https://img.shields.io/badge/function-blue)

Checks if the current client is running an interface version equal to or newer than the specified.

***

### namespace:HasBuild(_buildVersion_) ![](https://img.shields.io/badge/function-blue)

Checks if the current client is running a build version equal to or newer than the specified.

***

### namespace:RegisterCallback(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a `callback` with an `event` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry).

***

### namespace:UnregisterCallback(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters an existing `callback` with an `event` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry).

***

### namespace:UnregisterAllCallbacks(_event_) ![](https://img.shields.io/badge/function-blue)

Unregisters all callbacks registered with the `event` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry).

***

### namespace:IsCallbackRegistered(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Checks if the `event` is registered with the `callback` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry).

***

### namespace:TriggerCallback(_event_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Trigger the callback `event` (with optional arguments) in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry).

***

### namespace:Defer(_callback_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Defers a function `callback` (with optional arguments) until after combat ends.  
Callback can be the global name of a function.  
Triggers immediately if player is not in combat.

***

### namespace:DeferMethod(_object_, _method_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Defers a `method` on `object` (with optional arguments) until after combat ends.  
Triggers immediately if player is not in combat.

***

### namespace:DeferEvent(_event_, _callback_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Defers a function `callback` (with optional arguments) until after combat ends and `event` has triggered.
Triggers when `event` triggers if not in combat.

***

### namespace:DeferUnitEvent(_event_, _...unit_, _callback_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Defers a function `callback` (with optional arguments) until after combat ends and `event` has triggered for _unit_(s).
Triggers when `event` triggers if not in combat.

***

### namespace.eventMixin ![](https://img.shields.io/badge/object-teal)

A multi-purpose [event](https://warcraft.wiki.gg/wiki/Events)-[mixin](https://warcraft.wiki.gg/wiki/API:Mixin).

These methods are mixed into `namespace`, and thus are available directly, e.g:

```lua
namespace:RegisterEvent('BAG_UPDATE', function(self, ...)
    -- do something
end)
```

***

### namespace.eventMixin:RegisterEvent(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a [frame `event`](https://warcraft.wiki.gg/wiki/Events) with the `callback` function.  
If the callback returns truthy it will be unregistered.

***

### namespace.eventMixin:UnregisterEvent(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters a [frame `event`](https://warcraft.wiki.gg/wiki/Events) from the `callback` function.

***

### namespace.eventMixin:UnregisterAllEvents([_callback_]) ![](https://img.shields.io/badge/function-blue)

Unregisters all [frame events](https://warcraft.wiki.gg/wiki/Events) and [`unit`](https://warcraft.wiki.gg/wiki/UnitToken)-specific events, or specifically from the `callback` function.

***

### namespace.eventMixin:IsEventRegistered(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Checks if the [frame `event`](https://warcraft.wiki.gg/wiki/Events) is registered with the `callback` function.

***

### namespace.eventMixin:TriggerEvent(_event_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Manually trigger the `event` (with optional arguments) on all registered callbacks.  
If the callback returns truthy it will be unregistered.

***

### namespace.eventMixin:RegisterUnitEvent(_event_, _...unit_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a [`unit`](https://warcraft.wiki.gg/wiki/UnitToken)-specific [frame `event`](https://warcraft.wiki.gg/wiki/Events) with the `callback` function.  
If the callback returns truthy it will be unregistered for that unit.

***

### namespace.eventMixin:UnregisterUnitEvent(_event_, _...unit_, _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters a [`unit`](https://warcraft.wiki.gg/wiki/UnitToken)-specific [frame `event`](https://warcraft.wiki.gg/wiki/Events) from the `callback` function.

***

### namespace.eventMixin:IsUnitEventRegistered(_event_, _...unit_, _callback_) ![](https://img.shields.io/badge/function-blue)

Checks if the [`unit`](https://warcraft.wiki.gg/wiki/UnitToken)-specific [frame `event`](https://warcraft.wiki.gg/wiki/Events) is registered with the `callback` function.

***

### namespace.eventMixin:TriggerUnitEvent(_event_, _unit_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Manually trigger the [`unit`](https://warcraft.wiki.gg/wiki/UnitToken)-specific `event` (with optional arguments) on all registered callbacks.  
If the callback returns truthy it will be unregistered.

***

### namespace:OnLoad() ![](https://img.shields.io/badge/function-blue)

Shorthand for the [`ADDON_LOADED`](https://warcraft.wiki.gg/wiki/ADDON_LOADED) event for the addon.

Usage:
```lua
function namespace:OnLoad()
    -- I'm loaded!
end
```

***

### namespace:OnLogin() ![](https://img.shields.io/badge/function-blue)

Shorthand for the [`PLAYER_LOGIN`](https://warcraft.wiki.gg/wiki/PLAYER_LOGIN) event.

Usage:
```lua
function namespace:OnLogin()
    -- player has logged in!
end
```

***

### namespace:OnLogout() ![](https://img.shields.io/badge/function-blue)

Shorthand for the [`PLAYER_LOGOUT`](https://warcraft.wiki.gg/wiki/PLAYER_LOGOUT) event.

Usage:
```lua
function namespace:OnLogout()
    -- player is logging out!
end
```

***

### namespace:_event_ ![](https://img.shields.io/badge/function-blue)

Registers an event to a method on the namespace with the same name.

Usage:
```lua
function namespace:BAG_UPDATE(bagID)
    -- do something
end
-- or
namespace.BAG_UPDATE = function(self, bagID)
    -- do something
end
```

***

### namespace:RegisterSlash(_...command_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers chat slash `command`(s) with a `callback` function.

Usage:
```lua
namespace:RegisterSlash('/hello', '/hi', function(input)
    print('Hi')
end)
```

***

### namespace:pack(_..._) ![](https://img.shields.io/badge/function-blue)

Packs variable arguments into a table, along with a field `n` which holds the number of arguments.

Functionally equivalent to [table.pack](https://www.luadocs.com/docs/functions/table/pack) from Lua 5.2 and TableUtil's [`SafePack`](https://www.townlong-yak.com/framexml/go/SafePack).

***

### namespace:unpack(_tbl_[, _first_][, _last_]) ![](https://img.shields.io/badge/function-blue)

Unpacks an indexed table `tbl`.  
By default it will start at the first index unless `first` is provided, and the last index defined
by [`namespace:pack`](#namespacepack-) or `last` if provided.

Functionally equivalent to [table.unpack](https://www.luadocs.com/docs/functions/table/unpack) from Lua 5.2.

***

### namespace:T([_tbl_[, _index_]]) ![](https://img.shields.io/badge/function-blue)

Returns the table _`tbl`_ with meta methods. If _`tbl`_ is not provided a new table is created.  
Optionally provide an extra fallback `index` function, which will be called like `__index`.

Included are all meta methods from the [`table` library](https://warcraft.wiki.gg/wiki/Lua_functions#Table_library), as well as a few extra handy methods:

- `tbl:merge(t)` merges the supplied table `t` into the table by key (recursively), then returns it
    - can also be used by using an addition arithmetic metamethod
- `tbl:random()` returns a random value from the table
- `tbl:copy(shallow)` creates and returns a copy of the table

Example usage:

```lua
local t = namespace:T{'one', 'two'}
t:insert('three')
t:count() --> 3
t:concat(', ') --> 'one, two, three'

local n = namespace:T{one = 1, two = 2}
n + {three = 3} --> {one = 1, two = 2, three = 3}
```

***

### namespace:IsAddOnEnabled(_addonName_) ![](https://img.shields.io/badge/function-blue)

Checks whether the addon exists, is loadable, and is enabled.

***

### namespace:HookAddOn(_addonName_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a hook for when an addon with the name `addonName` loads with a `callback` function.

***

### namespace.L ![](https://img.shields.io/badge/object-teal)

Metatable used specifically for managing localizations, see below for interactions.

***

### namespace.L(_locale_) ![](https://img.shields.io/badge/function-blue)

Returns a localization object specific to the given `locale`.

Usage:
```lua
local L = namespace.L('frFR')
-- see methods below
```

***

### namespace.L(_locale_)[`string`] ![](https://img.shields.io/badge/object-teal)

Sets a localization `string` for the given `locale`.

Usage:
```lua
local L = namespace.L('deDE')
L['New string'] = 'Neue saite'
```

***

### namespace.L[`string`] ![](https://img.shields.io/badge/object-teal)

Reads a localized `string` for the active locale.  
If a localized string for the active locale is not available the `string` will be read back.

Usage:
```lua
print(namespace.L['New string']) --> "Neue saite" on german clients, "New string" on all others
print(namespace.L['Unknown']) --> "Unknown" on all clients since there are no localizations
```

***

### namespace:RegisterMapSettings(_savedvariable_, _settings_) ![](https://img.shields.io/badge/function-blue)

Registers a set of `settings` to inject into the world map tracking menu.  
The values will be stored by the `settings`' objects' `key` in `savedvariables`.

The `settings` object is identical to the one for [namespace:RegisterSettings()](#namespaceregistersettingssavedvariables-settings-), except `parent` is ignored since menus can't indent elements.

If used together with `namespace:RegisterSettings()`, the `savedvariable` must be the same.

***

### namespace:Hide(_object_[, _child_, _..._]) ![](https://img.shields.io/badge/function-blue)

Forcefully hide an `object`, or its `child`.  
It will recurse down to the last child if provided.

Usage:
```lua
namespace:Hide('ChatFrame2')
namespace:Hide('MinimapCluster', 'InstanceDifficulty')
namespace:Hide(someFrame, 'ResetButton')
```

***

### namespace:GetCreatureName(_creatureID_) ![](https://img.shields.io/badge/function-blue)

Returns the name for the NPC by the given `npcID`.

* Warning: this depends on the cache, and might not yield results the first time.

***

### namespace:GetItemLinkFromID(_itemID_) ![](https://img.shields.io/badge/function-blue)

Generates an [item link](https://warcraft.wiki.gg/wiki/ItemLink) from `itemID`.  
This is a crude generation and won't have valid data for complex items.

***

### namespace:GetPlayerMapID() ![](https://img.shields.io/badge/function-blue)

Returns the ID of the current map/zone the player is located in.

***

### namespace:GetPlayerPosition(_mapID_) ![](https://img.shields.io/badge/function-blue)

Returns a position vector object of coordinates for the player in the given `mapID` (if they are valid).

***

### namespace:CreateColor(_r_, _g_, _b_[, _a_]) ![](https://img.shields.io/badge/function-blue)

Wrapper for CreateColor that can handle >1-255 range as well.  
Alpha (`a`) will always be in the 0-1 range.

***

### namespace:CreateColor(_hex_) ![](https://img.shields.io/badge/function-blue)

Wrapper for CreateColor that can handle hex colors (`RRGGBB` or `AARRGGBB`).

***

### namespace:FormatTime(_timeInSeconds_) ![](https://img.shields.io/badge/function-blue)

Formats the given `timeInSeconds` to a readable, but abbreviated format.

***

### namespace:SafeSetTrue(_object_, _key_) ![](https://img.shields.io/badge/function-blue)

Safely set `object`'s `key` to `true` without tainting it.

Note: This abuses Blizzard's `TextureLoadingGroupMixin` and may break if they change it.

***

### namespace:SafeSetNil(_object_, _key_) ![](https://img.shields.io/badge/function-blue)

Safely set `object`'s `key` to `nil` without tainting it.

Note: This abuses Blizzard's `TextureLoadingGroupMixin` and may break if they change it.

***

### namespace:GetEmptyBagSlot([_includeReagentBag_]) ![](https://img.shields.io/badge/function-blue)

Returns the bagID and slotIndex of the first empty bag slot, if any.

***

### namespace:GetOption(_key_) ![](https://img.shields.io/badge/function-blue)

Returns the value for the given option `key`.

***

### namespace:SetOption(_key_, _value_) ![](https://img.shields.io/badge/function-blue)

Sets a new `value` to the given options `key`.

***

### namespace:AreOptionsLoaded() ![](https://img.shields.io/badge/function-blue)

Checks to see if the savedvariables has been loaded in the game.

***

### namespace:RegisterOptionCallback(_key_, _callback_) ![](https://img.shields.io/badge/function-blue)

Register a `callback` function with the option `key`.

***

### namespace:TriggerOptionCallback(_key_, _value_) ![](https://img.shields.io/badge/function-blue)

Trigger all registered option callbacks for the given `key`, supplying the `value`.

***

### namespace:Print(_..._) ![](https://img.shields.io/badge/function-blue)

Prints out a message in the chat frame, prefixed with the addon name in color.

***

### namespace:Printf(_fmt_, _..._) ![](https://img.shields.io/badge/function-blue)

Wrapper for `namespace:Print(...)` and `string.format`.

***

### namespace:Dump(_object_[, _startKey_]) ![](https://img.shields.io/badge/function-blue)

Wrapper for [`DevTools_Dump`](https://www.townlong-yak.com/framexml/go/DevTools_Dump).

***

### namespace:DumpUI(_object_) ![](https://img.shields.io/badge/function-blue)

Similar to `namespace:Dump(object)`; a wrapper for the [graphical version](https://www.townlong-yak.com/framexml/go/DisplayTableInspectorWindow).

***

### namespace:RegisterSettings(_savedvariables_, _settings_) ![](https://img.shields.io/badge/function-blue)

Registers a set of `settings` with the interface options panel.  
The values will be stored by the `settings`' objects' `key` in `savedvariables`.

Should be used with the options methods below.

Usage:
```lua
namespace:RegisterSettings('MyAddOnDB', {
    {
        key = 'myToggle',
        type = 'toggle',
        title = 'My Toggle',
        tooltip = 'Longer description of the toggle in a tooltip',
        default = false,
    },
    {
        key = 'mySlider',
        type = 'slider',
        title = 'My Slider',
        tooltip = 'Longer description of the slider in a tooltip',
        default = 0.5,
        minValue = 0.1,
        maxValue = 1.0,
        valueStep = 0.01, -- (optional) step value, defaults to 1
        valueFormat = formatter, -- (optional) callback function or a string for string.format
        requires = 'myToggle', -- (optional) dependency on another setting (must be a "toggle")
    },
    {
        key = 'myMenu',
        type = 'menu',
        title = 'My Menu',
        tooltip = 'Longer description of the menu in a tooltip',
        default = 'key1',
        options = {
            {value = key1, label = 'First option'},
            {value = key2, label = 'Second option'},
            {value = key3, label = 'Third option'},
        },
        parent = 'mySlider', -- (optional) set another setting as its parent (indents this setting)
    },
    {
        key = 'myColor',
        type = 'color',
        title = 'My Color',
        tooltip = 'Longer description of the color in a tooltip',
        default = 'ffff00ff', -- "AARRGGBB" format
    }
})
```

***

### namespace:RegisterSubSettings(_name_, _settings_) ![](https://img.shields.io/badge/function-blue)

Registers a set of `settings` as a sub-category. `name` must be unique.  
The savedvariables will be stored in the main savedvariables alongside the root settings, so `key`s must be unique across all settings.

The `settings` are identical to that of `namespace:RegisterSettings`.

***

### namespace:RegisterSubSettingsCanvas(_name_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a canvas sub-category. This does not handle savedvariables.

`name` must be unique, and `callback` is called with a canvas `frame` as payload.

Canvas frame has a custom method `SetDefaultsHandler` which takes a callback as arg1.
This callback is triggered when the "Defaults" button is clicked.

***

### namespace:OpenSettings() ![](https://img.shields.io/badge/function-blue)

Opens the settings panel for this addon.

***

### namespace:RegisterSettingsSlash(_..._) ![](https://img.shields.io/badge/function-blue)

Wrapper for `namespace:RegisterSlash(...)`, except the callback is provided and will open the settings panel for this addon.

***

### namespace:ArgCheck(_arg_, _argIndex_, _types_[, _message_][, _..._]) ![](https://img.shields.io/badge/function-blue)

Checks if the argument `arg` at position `argIndex` is of `types`.  
Types can be one or multiple types, separated by |.

The `message` will be formatted with the variable arguments if provided.

***

### namespace:ArgAssert(_state_, _argIndex_, _message_[, _..._]) ![](https://img.shields.io/badge/function-blue)

If state is false; throw an error for arg at index `argIndex` with a `message`.

The `message` will be formatted with the variable arguments if provided.

***

### namespace:Assert(_state_, _message_[, _..._]) ![](https://img.shields.io/badge/function-blue)

If state is false; throw an error with a `message`.

The `message` will be formatted with the variable arguments if provided.

***

### namespace:CreateFrame(_..._) ![](https://img.shields.io/badge/function-blue)

A wrapper for [`CreateFrame`](https://warcraft.wiki.gg/wiki/API:CreateFrame), mixed in with `namespace.eventMixin`.

***

### namespace:CreateButton(_..._) ![](https://img.shields.io/badge/function-blue)

A wrapper for `namespace:CreateFrame(...)`, but will handle key direction preferences of the client.  
Use this specifically to create clickable buttons.

***

### namespace:GetTooltip(_..._) ![](https://img.shields.io/badge/function-blue)

Creates and returns a tooltip specific for the addon.  
The variable arguments are passed to [SetOwner](https://warcraft.wiki.gg/wiki/API:GameTooltip_SetOwner) if provided.

***

### namespace:GetTooltipWithDefaultAnchor([_owner_]) ![](https://img.shields.io/badge/function-blue)

Calls GetTooltip and anchors it to the default anchor.  
This is a safe alternate to GameTooltip_SetDefaultAnchor.

***

### namespace:HideTooltip() ![](https://img.shields.io/badge/function-blue)

Hide the tooltip created above.

***

### namespace:ShowShoppingTooltips() ![](https://img.shields.io/badge/function-blue)

Show shopping tooltips attached to the tooltip created above, if possible.

***

### namespace:HideShoppingTooltips() ![](https://img.shields.io/badge/function-blue)

Hide shopping tooltips attached to the tooltip created above.
