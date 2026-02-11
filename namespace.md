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

### namespace:HasVersion(_interfaceVersion_) ![](https://img.shields.io/badge/function-blue)

Checks if the current client is running an interface version equal to or newer than the specified.

***

### namespace:HasBuild(_buildNumber_[, _interfaceVersion_]) ![](https://img.shields.io/badge/function-blue)

Checks if the current client is running a build equal to or newer than the specified.  
Optionally also check against the interface version.

***

### namespace:RegisterCallback(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a `callback` with an `event` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry)..

***

### namespace:UnregisterCallback(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters an existing `callback` with an `event` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry)..

***

### namespace:UnregisterAllCallbacks(_event_) ![](https://img.shields.io/badge/function-blue)

Unregisters all callbacks registered with the `event` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry)..

***

### namespace:IsCallbackRegistered(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Checks if the `event` is registered with the `callback` in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry)..

***

### namespace:TriggerCallback(_event_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Trigger the callback `event` (with optional arguments) in the [CallbackRegistry](https://warcraft.wiki.gg/wiki/EventRegistry#CallbackRegistry)..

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

### namespace.eventMixin ![](https://img.shields.io/badge/object-teal)

A multi-purpose [event](https://warcraft.wiki.gg/wiki/Events)-[mixin](https://en.wikipedia.org/wiki/Mixin).

These methods are mixed into `namespace`, and thus are available directly, e.g:

```lua
namespace:RegisterEvent('BAG_UPDATE', function(self, ...)
    -- do something
end)
```

***

### namespace.eventMixin:RegisterEvent(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a [frame `event`](https://warcraft.wiki.gg/wiki/Events) with the `callback` function.  
If the callback returns positive it will be unregistered.

***

### namespace.eventMixin:UnregisterEvent(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters a [frame `event`](https://warcraft.wiki.gg/wiki/Events) from the `callback` function.

***

### namespace.eventMixin:UnregisterAllEvents([_callback_]) ![](https://img.shields.io/badge/function-blue)

Unregisters all [frame events](https://warcraft.wiki.gg/wiki/Events), or specifically from the `callback` function.

***

### namespace.eventMixin:IsEventRegistered(_event_, _callback_) ![](https://img.shields.io/badge/function-blue)

Checks if the [frame `event`](https://warcraft.wiki.gg/wiki/Events) is registered with the `callback` function.

***

### namespace.eventMixin:TriggerEvent(_event_[, _..._]) ![](https://img.shields.io/badge/function-blue)

Manually trigger the `event` (with optional arguments) on all registered callbacks.  
If the callback returns positive it will be unregistered.

***

### namespace.eventMixin:RegisterUnitEvent(_event_, _unit_[, _unitN,..._], _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a [`unit`](https://warcraft.wiki.gg/wiki/UnitId)-specific [frame `event`](https://warcraft.wiki.gg/wiki/Events) with the `callback` function.  
If the callback returns positive it will be unregistered for that unit.

***

### namespace.eventMixin:UnregisterUnitEvent(_event_, _unit_[, _unitN,..._], _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters a [`unit`](https://warcraft.wiki.gg/wiki/UnitId)-specific [frame `event`](https://warcraft.wiki.gg/wiki/Events) from the `callback` function.

***

### namespace.eventMixin:IsUnitEventRegistered(_event_, _unit_[, _unitN,..._], _callback_) ![](https://img.shields.io/badge/function-blue)

Checks if the [`unit`](https://warcraft.wiki.gg/wiki/UnitId)-specific [frame `event`](https://warcraft.wiki.gg/wiki/Events) is registered with the `callback` function.

***

### namespace.eventMixin:TriggerEvent(_event_, _unit_[, _unitN,..._][, _..._]) ![](https://img.shields.io/badge/function-blue)

Manually trigger the [`unit`](https://warcraft.wiki.gg/wiki/UnitId)-specific `event` (with optional arguments) on all registered callbacks.  
If the callback returns positive it will be unregistered.

***

### namespace.eventMixin:RegisterCombatEvent(_subEvent_, _callback_) ![](https://img.shields.io/badge/function-blue)

Registers a [combat `subEvent`](https://warcraft.wiki.gg/wiki/COMBAT_LOG_EVENT) with the `callback` function.  
If the callback returns positive it will be unregistered.

***

### namespace.eventMixin:UnregisterCombatEvent(_subEvent_, _callback_) ![](https://img.shields.io/badge/function-blue)

Unregisters a [combat `subEvent`](https://warcraft.wiki.gg/wiki/COMBAT_LOG_EVENT) from the `callback` function.

***

### namespace.eventMixin:TriggerCombatEvent(_subEvent_) ![](https://img.shields.io/badge/function-blue)

Manually trigger the [combat `subEvent`](https://warcraft.wiki.gg/wiki/COMBAT_LOG_EVENT) on all registered callbacks.  
If the callback returns positive it will be unregistered.

* Note: this is pretty useless on it's own, and should only ever be triggered by the event system.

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
    -- player has logged in!
end
```

***

### namespace:_event_ ![](https://img.shields.io/badge/function-blue)

Registers a  to an anonymous function.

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

### namespace:_event_([_..._]) ![](https://img.shields.io/badge/function-blue)

Manually trigger all registered anonymous `event` callbacks, with optional arguments.

Usage:
```lua
namespace:BAG_UPDATE(1) -- triggers the above example
```

***

### namespace:RegisterSlash(_command_[, _commandN,..._], _callback_) ![](https://img.shields.io/badge/function-blue)

Registers chat slash `command`(s) with a `callback` function.

Usage:
```lua
namespace:RegisterSlash('/hello', '/hi', function(input)
    print('Hi')
end)
```

***

### namespace:tsize(_tbl_) ![](https://img.shields.io/badge/function-blue)

Returns the number of entries in the table `tbl`.  
Works for associative tables as opposed to `#table`.

***

### namespace:startswith(_str_, _contents_) ![](https://img.shields.io/badge/function-blue)

Checks if the first string starts with the 2nd string.

***

### namespace:T([_tbl_]) ![](https://img.shields.io/badge/function-blue)

Returns the table _`tbl`_ with meta methods. If _`tbl`_ is not provided a new empty table is used.

Included are all meta methods from the `table` library, as well as a few extra handy methods:

- `tbl:size()` returns the number of entries in the table
- `tbl:contains(value)` returns `true` if the table contains the given `value`, otherwise `false`
- `tbl:merge(t)` merges (and returns) the table with the supplied table `t`
    - can also be used by using an addition arithmetic metamethod

It's also possible to add extra meta methods by supplying mixins through the variable argument.

Example usage:

```lua
local t = namespace:T{'one', 'two'}
t:insert('three')
t:size() --> 3
t:contains('four') --> false
t + {'five', 'six'} --> {'one', 'two', 'three', 'five', 'six'}
```

***

### namespace:sub(_string_, start[, stop])

UTF-8 aware [`string.sub`](https://warcraft.wiki.gg/wiki/API_strsub).

***

### namespace:IsAddOnEnabled(addonName) ![](https://img.shields.io/badge/function-blue)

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

### namespace:ArgCheck(arg, argIndex, type[, type...]) ![](https://img.shields.io/badge/function-blue)

Checks if the argument `arg` at position `argIndex` is of `type`(s).

***

### namespace:GetUnitID(_unit_) ![](https://img.shields.io/badge/function-blue)

Returns the creature ID for the given [`unit`](https://warcraft.wiki.gg/wiki/UnitId).

***

### namespace:GetCreatureName(_creatureID_) ![](https://img.shields.io/badge/function-blue)

Returns the name for the NPC by the given `npcID`.

* Warning: this depends on the cache, and might not yield results the first time.

***

### namespace:GetItemLinkFromID(_itemID_) ![](https://img.shields.io/badge/function-blue)

Generates an [item link](https://warcraft.wiki.gg/wiki/ItemLink) from an `itemID`.  
This is a crude generation and won't have valid data for complex items.

***

### namespace:GetPlayerMapID() ![](https://img.shields.io/badge/function-blue)

Returns the ID of the current map/zone the player is located in.

***

### namespace:GetPlayerPosition(_mapID_) ![](https://img.shields.io/badge/function-blue)

Returns the `x` and `y` coordinates for the player in the given `mapID` (if they are valid).

***

### namespace:GetUnitAura(_unitID_, _spellID_) ![](https://img.shields.io/badge/function-blue)

Returns the aura by `spellID` on the [`unitID`](https://warcraft.wiki.gg/wiki/UnitId), if it exists.

***

### namespace:CreateColor(r, g, b[, a]) ![](https://img.shields.io/badge/function-blue)

Wrapper for CreateColor that can handle >1-255 range as well.  
Alpha (`a`) will always be in the 0-1 range.

***

### namespace:CreateColor(hex) ![](https://img.shields.io/badge/function-blue)

Wrapper for CreateColor that can handle hex colors (both `RRGGBB` and `AARRGGBB`).

***

### namespace:FormatTime(_timeInSeconds_) ![](https://img.shields.io/badge/function-blue)

Formats the given `timeInSeconds` to a readable, but abbreviated format.

***

### namespace:Hide(_object_[, _child_,...]) ![](https://img.shields.io/badge/function-blue)

Forcefully hide an `object`, or its `child`.  
It will recurse down to the last child if provided.

Usage:
```lua
namespace:Hide('ChatFrame2')
namespace:Hide('MinimapCluster', 'InstanceDifficulty')
namespace:Hide(someFrame, 'ResetButton')
```

***

### namespace:Print(_..._) ![](https://img.shields.io/badge/function-blue)

Prints out a message in the chat frame, prefixed with the addon name in color.

***

### namespace:Printf(_fmt_, _..._) ![](https://img.shields.io/badge/function-blue)

Wrapper for `namespace:Print(...)` and `string.format`.

***

### namespace:Dump(_object_[, _startKey_]) ![](https://img.shields.io/badge/function-blue)

Wrapper for `DevTools_Dump`.

***

### namespace:DumpUI(_object_) ![](https://img.shields.io/badge/function-blue)

Similar to `namespace:Dump(object)`; a wrapper for the graphical version.

***

### namespace:CreateMapPinTemplate(_name_[, _pinMixin_]) ![](https://img.shields.io/badge/function-blue)

Creates and returns a world map pin template and pool with safe passthrough button support.  
The `pinMixin` inherits `MapCanvasPinMixin`.

***

### namespace:AddMapPinProvider(_name_[, _pinMixin_[, _providerMixin_]]) ![](https://img.shields.io/badge/function-blue)

Creates, registers, and returns a world map pin provider (and pins) with a few features:

* taint-safe passthrough right button for the pins (see [namespace:CreateMapPinTemplate()](#namespacecreatemappintemplate-name-pinmixin-))
* taint-safe event handler (same API as `MapCanvasDataProviderMixin` which it inherits)
* short-hands for pin management:
  * `self:AcquirePin([...])`
  * `self:RemoveAllPins()`
  * `self:EnumeratePins()`
  * `self:GetNumPins()`
  * `self:HasPins()`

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
        default = 'ff00ff', -- either "RRGGBB" or "AARRGGBB" format, the latter enables opacity
    }
})
```

***

### namespace:RegisterSubSettings(_name_, _settings_) ![](https://img.shields.io/badge/function-blue)

Registers a set of `settings` as a sub-category. `name` must be unique.  
The savedvariables will be stored under the main savedvariables in a table entry named after `name`.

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

### namespace:TriggerOptionCallbacks(_key_, _value_) ![](https://img.shields.io/badge/function-blue)

Trigger all registered option callbacks for the given `key`, supplying the `value`.

***

### namespace:RegisterMapSettings(_savedvariable_, _settings_) ![](https://img.shields.io/badge/function-blue)

Registers a set of `settings` to inject into the world map tracking menu.  
The values will be stored by the `settings`' objects' `key` in `savedvariables`.

The `settings` object is identical to the one for [namespace:RegisterSetting()](#namespaceregistersettingssavedvariables-settings-).

***

### namespace:CreateFrame(_..._) ![](https://img.shields.io/badge/function-blue)

A wrapper for [`CreateFrame`](https://warcraft.wiki.gg/wiki/API_CreateFrame), mixed in with `namespace.eventMixin`.

***

### namespace:CreateButton(...) ![](https://img.shields.io/badge/function-blue)

A wrapper for `namespace:CreateFrame(...)`, but will handle key direction preferences of the client.  
Use this specifically to create clickable buttons.

***

### namespace:GetTooltip(_..._) ![](https://img.shields.io/badge/function-blue)

Creates and returns a tooltip specific for the addon.  
The variable arguments are passed to [SetOwner](https://warcraft.wiki.gg/wiki/API_GameTooltip_SetOwner) if provided.

***

### namespace:HideTooltip() ![](https://img.shields.io/badge/function-blue)

Hide the tooltip created above.

***

### namespace:CreateScrollList(_parent_) ![](https://img.shields.io/badge/function-blue)

Creates and returns a scroll box with scroll bar and a data provider in a list representation.  
It gets automatically sized to fill the space of the parent.

It provides the following methods, and is initialized whenever data is provided, so do that last.

* `list:SetInsets([top], [bottom], [left], [right])` - sets scroll box insets (all optional)
* `list:SetElementType(kind)` - sets the element type or template (required)
* `list:SetElementHeight(height)` - sets the element height (required)
* `list:SetElementSpacing(spacing)` - sets the spacing between elements (optional)
* `list:SetElementSortingMethod(callback)` - sets the sort method for element data (optional)
* `list:SetElementOnLoad(callback)` - sets the OnLoad method for each element (optional)
    * the callback signature is `(element)`
* `list:SetElementOnUpdate(callback)` - sets the callback for element data updates (optional)
    * the callback signature is `(element, data)`
* `list:SetElementOnScript(script, callback)` - sets the script handler for an element (optional)
* `list:AddData(...)`
* `list:AddDataByKeys(table)`
* `list:RemoveData(...)`
* `list:ResetData()`

***

### namespace:CreateScrollGrid(_parent_) ![](https://img.shields.io/badge/function-blue)

Creates and returns a scroll box with scroll bar and a data provider in a grid representation.  
It gets automatically sized to fill the space of the parent.

It provides the following methods, and is initialized whenever data is provided, so do that last.

* `grid:SetInsets([top], [bottom], [left], [right])` - sets scroll box insets (all optional)
* `grid:SetElementType(kind)` - sets the element type or template (required)
* `grid:SetElementHeight(height)` - sets the element height (required)
* `grid:SetElementWidth(width)` - sets the element width (required)
* `grid:SetElementSize(width[, height])` - sets the element width and height, shorthand for the two above, height falls back to width if not provided
* `grid:SetElementSpacing(horizontal[, vertical])` - sets the spacing between elements, vertical falls back to horizontal if not provided  (optional)
* `grid:SetElementSortingMethod(callback)` - sets the sort method for element data (optional)
* `grid:SetElementOnLoad(callback)` - sets the OnLoad method for each element (optional)
    * the callback signature is `(element)`
* `grid:SetElementOnUpdate(callback)` - sets the callback for element data updates (optional)
    * the callback signature is `(element, data)`
* `grid:SetElementOnScript(script, callback)` - sets the script handler for an element (optional)
* `grid:AddData(...)`
* `grid:AddDataByKeys(table)`
* `grid:RemoveData(...)`
* `grid:ResetData()`
