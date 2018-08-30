### element:OverrideUpdateTooltip()

Used to completely override the internal function for updating the tooltip.

- `self` - the Experience element


### element:OverrideUpdateColor(_isHonor, isRested_)

Used to completely override the internal function for updating the widget's colors.

- `self`     - the Experience element
- `isHonor`  - indicates if the player is currently tracking honor or not _(boolean)_
- `isRested` - indicates if the player has any exhaustion _(boolean)_


### element.Override(_self, event, unit_)

Used to completely override the internal update function.  
Overriding this function also disables the [Callbacks](Callbacks).

- `self`  - the parent object
- `event` - the event triggering the update _(string)_
- `unit`  - the unit accompanying the event _(variable(s))_


### element.OverrideVisibility(_self, event, unit_)

Used to completely override the element's visibility update process.  
The internal function is also responsible for (un)registering events related to the updates.

- `self`  - the parent object
- `event` - the event triggering the update _(string)_
- `unit`  - the unit accompanying the event _(variable(s))_
