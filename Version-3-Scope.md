# Description
Typhon v3 is a full overhaul and rewrite of previous versions. During this change, I intend to bring Typhon's abilities and jobs more inline with what RimWorld's vanilla systems expect. This effort should ensure there's less odd bugs in the mod's code, because there should be less mod code. Also, Typhon being psyhic creatures means this re-write will rely on Royalty, for psychic stats and abilities.

## Goals
### Abilities
Previously, most abilities were custom jobs and logic. I'd like to refactor them all to be custom psycasts, each that will be usable by colonists
- **Mimic Matter**: Lets a pawn transform into a nearby building, avoiding being noticed by hostiles.
- **Phantom Shift**: Allow pawns to teleport themselves to a nearby location, similar to skips, but only applicable to themselves. when used by a non-typhon pawn, it'll leave a shadow of a being behind, attracting the attention of enemies.
- **Phantom Genesis**: Uses a corpse to spawn a phantom under the faction of the pawn that used it. This phantom will wander and attack nearby enemies.
- **Kinetic Blast**: Shoots a powerful, slow moving ball that does blunt damage.
- **Superthermal**: Creates a trap that explodes when a hostile pawn is in proximity.
- **Psychoshock**: A short wave blast that reduces Psyfocus.
- **Mind Control**: Does what it says on the tin, converts pawns to the user's faction immediately, though any amount of damage will revert this affect.
- **Machine Mind**: Similar to Mind control, but for electronics or mechanoids only.
### Creatures
#### Mimic
The mimic typhon hides using the Mimic Matter ability, and ambushes unsuspecting prey.
##### Variants
- **Greater Mimic**: A more powerful, more resilient, more spikey version of mimics. They have an ability to latch onto the faces of colonists, dealing a great amount of damage, stunning them as well.
- **Thermal Mimic**: Similar to normal mimics, with an aura that causes nearby pawns to be ignited.
- **Voltaic Mimic**: Similar again to normal mimics, with an aura that applies EMP damage to nearby buildings and pawns.
- **Etheric Mimic**: Similar again to normal mimics, which on death creates a cloud of damaging... toxins? Something

#### Nightmare
Nightmare typhon will be large typhon that only appear when there are many typhon on the map already, or shown via events. In either case, they should be powerful typhon that are essentially beefed up Phantoms They should be considered a boss event.

#### Phantoms
Phantom typhon wander the area and use their psycast abilities to teleport around melee targets, as well as shoot their kinetic orbs.
##### Variants
- **Thermal Phantoms**: Fire-imbued Phantoms, with the Superthermal ability.
- **Etheric Phantoms**: More powerful psychic Phantoms, with a more powerful Phantom Shift, which creates a secondary phantom. They also leave behind a damaging substance when they die.
- **Voltaic Phantom**: Electricity-imbued Phantoms, with an electrified Kinetic Blast, and an emp field to disable turrets and other electronics.

#### Weavers
Weavers are mutated Mimics, and should patrol an area, spawning additional variants of typhon using nearby corpses, such as phantoms and cystoids. They also have a shield which causes those who attack it to run in fear.

#### Telepaths
Telepaths should mind control pawns they come across, using them as bodyguards and weapons, by blowing up the brains of those they control. Mind-controlled pawns should stay near their master.

#### Technopaths
Technopaths should control electronic buildings, such as turrets, as well as be able to hijack the cpus of mechanoids, turning them to the typhon's will

#### Cystoids
Small typhon, which in gravity roll around slowly, but explode dealing a radiation toxin damage.