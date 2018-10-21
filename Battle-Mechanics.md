## Introduction

It's important to understand what the battle mechanics in this game represent, because it's a little less straightforward than most RPGs. 

This is a game about a fighting sport. So, the battle mechanics partially reflect the more-or-less arbitrary rules of that sport. But it is also, specifically, a game that involves characters who are either outright cheating at this sport or are, at least, playing very unconventionally. So, it would not suffice to implement only the rules of the "conventional" game.

In-universe, the uMon Corporation has added a "rock paper scissors" system of _Elemental_ typings to their various fighting mons, to enhance the tactical complexity of their sport. (And to require people to assemble teams with complementary elemental types for serious competition, naturally.) While many mons do have obvious thematic affinity in their design for some element or another, and may include special hardware to support that (e.g. the ability to shoot jets of water), elemental weaknesses and resistances are largely artificial. The _physical_ effect of a mon shooting a jet of water from a water-based elemental attack is not likely to be little more than knocking small opponents over. However, uMon's elemental typing system would cause a mon struck by this attack to suffer some greater damage - at a minimum, what would be imposed by the natural damage of the attack, but potentially much more, if there was a type weakness. Additional elemental damage is inflicted by the victim's uMon "upgrade" on itself, "in software" as it were.

Mons other than uMon-sanctioned sport mons do not participate in this Elemental typing system, and are "typeless." Typeless mons have no type weaknesses, and take the minimum (natural) damage from all typed attacks. Of course, some elemental attacks, like those involving large amounts of fire, for example, can still be rather damaging to typeless mons. Typeless mons are affected normally by the _typeless attacks_ (kicks, punches, bites, etc) that many mons possess (including sport mons.) However, many typeless mons made for utilitarian purposes like construction or security are very durable. On the other hand, typeless mons aren't equipped to inflict elemental attacks either (with one notable exception for part of the game.)


## Stat System

Stats are not directly exposed to the player through e.g. the character tabs. Players can get information about their mons' stats in several ways, most commonly on a five-point 'adjective' scale from various NPCs:
'bad', [0-0.20); 'poor', [0.20-0.40); 'fair', [0.40-0.60); 'good', [0.60-0.80); 'great', [0.80-1]. 

### Combat Stats
These stats are on a normalized scale of [0-1] (real numbers). (For display purposes, they can be depicted as fixed point 0-100.)

 * Strength. Affects how much damage typeless attacks do. 
 * Durability. Affects easily damaged the mon is by typeless attacks and by the natural damage of elemental attacks.
 * Endurance. Affects how long the mon can fight before becoming fatigued.
 * Dexterity. Affects chance to hit with attacks that can miss.
 * Elemental Defence. Reduces the (artificial) elemental damage the mon takes from elemental attacks.
 * Elemental Attack. Increases the (artificial) elemental damage the mon's elemental attacks inflict.
 * Agility. Affects chance to be hit with attacks that can miss, and frequency of actions.
 * Willpower. Affects the morale of the mon, and the chance to be stunned by attacks.

The stat values are affected by a mon's _potential_, another set of hidden stats governing the maximum levels to which the combat stats might grow with training. These vary between mon species, and to some extent between individuals within the species. The stats of an individual mon will increase to meet their potential when those stats are exercised (used) e.g. in battle.

### Personality Stats

Mons have individual personalities, which are also modelled. Mons' relationships with their teammates and their coach are tracked.

Individual Stats
 * Rationality
 * Initiative 
 * Kindness
 * Obedience 

Per-other Personality Stats (Relationships)
 * Affection
 * Trust
 * Respect

