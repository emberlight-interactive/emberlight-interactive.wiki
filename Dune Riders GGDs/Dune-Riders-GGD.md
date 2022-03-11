# Dune Riders

## Primal Urges

- Hunting (Destroy enemy convoys)
- Gathering (Find abandoned sites to collect resources from)
- Exploring (Travel procedural road looking for opportunities)
- Building social status (build tribe, pay for new "mercenaries")
- Escape the predator (later trying to escape bandit convoys)
- Social Acceptance

## High Concept

Obtain fuel to support your village's survival and migration to "the ring" (security). With your own an armed vehicle, explore an open world, find points of interest to gather fuel, precious metal and scrap metals. Hire mercenaries to expand your company. Hunt bandit parties and crime convoys for higher payouts of resources to support your objectives.

## Gameplay Mechanics

### Victory Conditions

Collect enough gas to support and migrate village to The Ring

### First Minute After Menus

Opening scene of earth from space showing tidally locked planet, female dialogue, "need to get our people to safety" (overall objective), black screen with car revving to signal start of game, short tutorial, off to roaming

### Game Flow

```mermaid
flowchart
  A[Deposit Gas at village] --> B["Forage (Explore)"]
  B --> A
  B --> C[Hire Mercenaries]
  C --> D[Battle Other Companies]
  D --> A
  C --> E[Assault Outposts]
  E --> A
```

**Drive**
- b -> Accelerate
- a -> break / reverse
- y -> Shoot
- x -> reload ? package weapon ? swap weapon type ?
- Use wheel to steer
- Players moves around a procedurally generated desert
- In vehicle should be stats on gas, scrap precious metal and their burn rate
- In vehicle should be a map of the surrounding procedural area
- [Later] Patches of mud that allow for skidding
- [Later] Heightened terrain and "jumping" (crushing vehicles)

**Forage**
- Found while exploring in procedurally generated "points of interest"
- Shoot resource to release "suckable resource" (fuel, scrap metal, precious metal)

**Deposit at village**
- Greeted by villager
- ...
- When enough gas has been spent to move tribe it acts as a master save point for when the tribe dies. This is different from when the player dies
- Increased tribe upkeep due to environment and reducing resources should hopefully provide incentive to migrate, bandit companies and outposts become harder and harder
- [Later] Providing extra resources (scrap metal + precious metal) will result in an "investment" (increases in frequency of more powerful "tribally branded" surprise vehicles to convoy)

**Hire Mercenaries**
- Found while exploring in procedurally generated "points of interest"
- Mercenary's armoured cars are generated in a random configuration 
  - Chassis: Light (fast-weak), Medium (medium-medium), Heavy (slow-heavy)
  - Turret: Long Range slow, Medium Range medium, short range fast
  - [Later] Ram: Heavy (gas intensive)?, Medium, Light
- Approaching mercenaries displays prompt showing precious metal cost and car stats

**Battle Other Companies**
- Randomly generated groups crossing the player
- Player can choose to engage based on what they can see
- Cars attack once the player gets too close or shoots at the convoy
- Cars have battle AI that allows them a primitive sense of strategy and aiming
  - Weakened cars attempt to create distance from the battle
  - AI depends on car configuration

**Assault Outposts**
- Procedurally generated throughout desert
- Can have a 4, 6 or 10 turret configuration
- Upon destruction drops resources 

### Resource Types

Gas - Fuel to continue driving, (later: can sell for upgrades)
Precious Metal - Purchase new mercenaries
Scrap Metal - Repairs + Upgrades (Later)

### Last Minute



## Story

An event caused earth to gradually stop spinning and become tidally locked with the sun. This caused one side to be baking hot and the other side to freeze with only a habitable "ring" around the planet.

The "dead zone" far from the ring became home to bands of scavengers and looters

A tribe of people living in the dead zone far from the ring are encountering infastructure difficulties due to the environment and now need to evacuate to the ring. They need fuel to survive and get there and it is the players job to save them.