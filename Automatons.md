Key Functions Lua
* `/scripts/actions/abilities/pets/attachments`
* `/scripts/actions/abilities/pets/automaton`
* `/scripts/globals/automaton.lua`
* `/scripts/globals/automatonweaponskills.lua`

Key Functions C++
* `/src/map/ai/controllers/automaton_controller.cpp`
* `/src/map/entities/automatonentity.cpp`

Key SQL Tables
* `/sql/automaton_abilities.sql`

Automaton Attachments (that grant abilities)
* Upon equipping an ability attachment (like Flashbulb which is implemented), the attachment is subscribed to the `AUTOMATON_ATTACHMENT_CHECK` event listener with a function to execute when the event occurs.
* `/src/map/ai/controllers/automaton_controller.cpp` -> `DoCombatTick` has a `TryAction` block that calls `TryAttachment`.
* `TryAttachment` calls any listeners currently subscribed to `AUTOMATON_ATTACHMENT_CHECK`.
* The subscribed function gets executed and checks various things like ability recast, number of active maneuvers, etc.
* If all of the checks pass then the ability is used via `useMobAbility` from `/src/map/lua/lua_baseentity.cpp`.
* The `onAutomatonAbility` function in `/scripts/actions/abilities/pets/automaton` catches this and actually performs the ability.
