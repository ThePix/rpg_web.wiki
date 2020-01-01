There are two types of attack available, a generic "Attack" and a specific "WeaponAttack". They are set up a little differently.

# WeaponAttack

At its simplest a weapon attack just needs the name of the weapon and the bonus the character has with that weapon. In thisd example, Jon has two weapon attacks, both with skill 2.

```
  new Char({name:"Jon", hits:35, pc:true, attacks:[
    new WeaponAttack("Warhammer", 2),
    new WeaponAttack("Unarmed", 2),
  ]}),
```

The weapon name must match one of the twenty-nine in the list in models/attack.js.

You can further modify the weapon by including additional data in a dictionary:

```
    new WeaponAttack("Broad sword", 2, {
      special:'silver',
      desc:'The silver sword of Al-Garith',
    }),
```

This data is exactly the same as that for the generic attack.

# Generic Attack

A lot of attacks are rather more complex, so we need to have more flexibility when setting them up. Here is a fairly simple example that is flagged as being fire-based and can have any number of primary targets ("999" indicates any number).

```
    new Attack("Fireball", {
      primaryMax:999,
      icon:'magic',
      special:'fire',
    }),
```

The next example is more complicated. It has no primary targets, but any number of secondary targets. Targets use their "will" to resist the effect (which automatically indicates it ignores shields and armour). the "desc" will appear when the GM selects this attack, and so can be used to remind her about the effects of the attack.

```
    new Attack("Psych-ball", {
      primaryMin:0,
      primaryMax:0, 
      secondaryMax:999, 
      resist:"will",
      secondaryDamage:'d6',
      icon:'magic',
      special:'mind'
      desc:'Affects anyone in AoE!', 
    }),
```

# Options

_primaryMax_ The maximum number of primary targets (defaults to 1, use 999 to indicate unlimited).

_primaryMin_ The minimum number of primary targets (defaults to 1).

_secondaryMax_ The maximum number of secondary targets (defaults to 0, use 999 to indicate unlimited).

_secondaryMin_ The minimum number of secondary targets (defaults to 0).

_bonus_ The characters bonus (skill) with this attack.

_primaryDamage_ The damage dice for a primary attack, in the usual RPG format (eg "d4", "3d6", "2d8+2"; defaults to "d4").

_secondaryDamage_ The damage dice for a secondary attack, in the usual RPG format, or as an integer (so no quote marks) to indicate a set amount.

_resist_ The attribute used to determine how readily the target can avoid the attack (one of "stamina", "reflex", "will" or "none"; defaults to "reflex").

_desc_ Some descriptive text reminding the GM of any oddities of this attack.

_icon_ One of "melee", "bow", "gun", "unarmed" or "magic" (defaults to "melee").

_special_ An attack can be flagged as special to have it affect creatures resistant to some attacks, one of "silver", "ice", "fire", "shock", "nether" or "mind".

_onMiss(char), onHit(char, hits), onCritical(char, hits)_ One of these functions will potentially fire when an attack is made, depending on the result.

