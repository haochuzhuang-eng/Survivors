# Changelog

All notable changes to **Survivors**.

## Dev code
- The dev panel (R) now asks for a dev code first; enter 1918 to unlock it (remembered until the tab is closed)

## Inferno visual fixes
- Platform glow trim moved below the surface so tops no longer flicker (z-fighting)
- Lava texture is now seamless and slowly flows

## Bigger, deadly lake
- Lake is much larger (radius 11 → 27) and a real basin; cabin moved to match
- Anything in deep water drowns: monsters, deer and squirrels vanish; the player drowns after about 6 seconds
- Squirrels no longer run away

## Realistic graphics
- Filmic (ACES) tone mapping, soft 2048 shadows, smooth shading instead of faceted
- Gradient sky dome with a sun glow that follows the day/night cycle, plus sky/ground bounce light
- Glossy lake surface and a subtle vignette
- Dev panel toggle "Realistic graphics OFF" to compare

## Wizard tower quest
- Wizard tower on the far side of the map: tic-tac-toe lock, bookshelves, floating candles, a cauldron and a staircase to the wizard.
- Quest: 3 Monsoon Shards and 5 pieces of gold open a portal to a long fiery parkour course (jump with Space inside the inferno, C elsewhere) with checkpoints and moving platforms.
- Magic wand (key 3): 2 second cooldown, stuns monsters for 5 seconds.
- Day 10 finale: a rune wakes on the opposite side of the map. Press E on the beat 10 times, a pillar of light strikes, meteors rain, the helicopter lands and a cinematic shows every creature destroyed.
- Block key moved from B to Q.
- Tower: removed the ledge bands and lamp posts, shrank the stair opening to the second floor, and cleared shelves from the stair landing.
- Flashlight is wider and brighter, with a close-range fill light so it works indoors.
- Squirrels now sprint away when you approach.
- Quest and rune beams are much taller so they can be seen from far away.
- Jumping is instant: hold the jump key to keep hopping, and a press just before landing still counts.
- Inferno platforms are thin panels with nothing underneath.
- On-screen messages stay up much longer.
- Fixed an invisible barrier that blocked the tower doorway after the lock opened, and an invisible push-back upstairs.
- Meteor impacts now sound like crashing debris.
- Dev panel (R or backquote key; rifle reload moved to V): cheats, teleports, quest stages, weather, monsters, time.

## Large map and houses
- Map expanded a lot, with fewer but much bigger houses (up to two stories).
- Flashlight now cuts through shadows in its beam.
- Entities collide with each other, and the player can't walk through mountains.

## Survival and creatures
- Goal shortened from 50 days to 10; the helicopter arrives at dawn of day 10.
- High score shows the farthest night survived.
- Loud death sounds, plus custom jumpscare image and sound support.
- Starvation and thirst no longer trigger a jumpscare, only the wraith does.
- More realistic wolf, stalker, spiders, squirrels, and owls that hoot at night.
- Several monster types that look different, a chance that none spawn, and a warning with monster info.
- Campfires no longer keep monsters away.

## World and weather
- Rolling hills, a denser forest, textured ground, shadows, stars and a moon.
- Birds that scatter when danger is near, and huntable deer.
- Several weather types, snow that piles up, wind-swayed bushes, and leaves that tumble in gusts.
- Axe chopping takes 7 hits, with a tree-falling animation; trees that fall on hills roll away and despawn.
- Cabin by a lake with a fishing pole.
- A very rare falling star that leaves a ray gun.

## First release
- First-person survival in the woods: solo play or a shared game code.
- Build, loot, and survive wolves and monsters at night, with creepy procedural music.
