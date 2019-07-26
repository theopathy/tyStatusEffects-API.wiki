When creating a status effect you need to call either `buff()` or `debuff()` these are exactly the same but declares wherever its a buff or a debuff. (CALL THESE FUNCTIONS IN "ty_update_drug_index" hook)

How do you decide if something is a buff or debuff? If it offers a positive effect most of the time it will be a buff even if it has a negative effect.

These two functions, take 3 parameters and it's important that you get these right. These are;

>**internal name** - This has to be a lower case string.

>**UID** - This has to be a unique int, calling the same uid will overwrite the status effect in weird ways. (MAX: 8192)

>**IsPseudo** - Bool *optional, these are based on conditions to be given to the player rather than given though an item.

```lua
local debuff_sickness = debuff("sickness",4) -- Oh, ah, ah, ah, ah 
debuff_sickness.description = "Decreases your health by 10%"
debuff_sickness.name = "Sickness" 
debuff_sickness.attributes = {["health"]=-0.1} 
debuff_sickness.icon = "wicons/02_3.png"
```

### Attributes
Attributes are static values that affect the player in predictable ways and are efficient and cheap ways to add drugs. They scale based on the amount of stacks, and the value its self is a float percentage. 0.2 Is 120% of the orignal value, so 
```lua 
drug.attributes = {["health"]=-0.5}
```

gives the player 50% more health.

