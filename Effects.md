# Effects
## Effects list
The effects are stored in `minebase.effects.list` but they can be also found in `minebase.m.effects`.
Here is an example of an effect:

```lua
minebase.effects.list = {
 slowness = {
        id = 1,
        owner = "minebase",
        name = 'Slowness',
        amplifiers = {
            { attr = 'I', value = 1, fov = 0.8 },
            { attr = 'II', value = 1.2, fov = 0.6 },
            { attr = 'III', value = 1.5, fov = 0.4 },
            { attr = 'IV', value = 1.7, fov = 0.1 }
        },
        icon = "minebase_slowness_icon.png"
    },
...
}
```
Then these two methods are added to the effect to enable its functionalities:
```lua
function minebase.effects.list.slowness:exec_effect(player, id_amplifier)
    local amplifier = self.amplifiers[id_amplifier or 1] or self.amplifiers[1];
    minebase.effects.players[player].modify_owner.speed = self;
    player:set_fov(amplifier.fov, true, 0.5);
    player:set_physics_override({
        speed = 0.7 ^ amplifier.value;
    });
end

function minebase.effects.list.slowness:reset_effect(player)
    if minebase.effects.players[player].modify_owner.speed == self then
        player:set_fov(0, false, 0.5);
        player:set_physics_override({
            speed = 1
        });
    end
end
```
I won't explain what the code does, it's just to show how to define a new effect. Also every new effect needs to be added in the table `minebase.effects.list` and not in `minebase.m.effects`.

## Add effects to player
```lua
--Add effect to a specified player, also handles the HUD
--@param player The player to apply the effect (userdata)
--@param effect The effect to use (from the table: #minebase.m.effects or #minebase.effects.list) (table)
--@param seconds The duration in seconds of the effect applied (number)
--@param amplifier The effect amplifier (a number, if exceeds the max id it's set to 1)
minebase.m.addEffectToPlayer(player, effect, seconds, amplifier)
```

## Remove effects from player
```lua
--Remove effect from a specified player, also handles the HUD
--@param player The player to remove the effect (userdata)
--@param effect The effect to remove (from the table: #minebase.m.effects or #minebase.effects.list) (table)
minebase.m.removEffectFromPlayer(player, effect)

--Remove all effects from a specified player, also handles the HUD
--@param player The player to remove the effects (userdata)
minebase.m.clearEffectsPlayer(player)
```