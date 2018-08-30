### element:PreUpdate(_unit_)

Called before the element has been updated.

- `self` - the Experience element
- `unit` - the unit for which the update has been triggered _(string)_


### element:PostUpdate(_unit, cur, max, rested, level, isHonor_)

Called after the element has been updated.

- `self`    - the Experience element
- `unit`    - the unit for which the update has been triggered _(string)_
- `cur`     - the unit's current experience/honor _(number)_
- `max`     - the unit's maximum experience/honor _(number)_
- `rested`  - the player's current exhaustion _(number)_
- `level`   - the unit's current experience/honor level _(number)_
- `isHonor` - indicates if the player is currently tracking honor or not _(boolean)_
