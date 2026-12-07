# Physgun Unbound

An addon for [VMod](https://modrinth.com/mod/vmod) (SpaceEye's Valkyrien Skies addon) on Forge 1.20.1: VMod's physgun picks up and moves **entities** too, not only ships. Hold them, pull them in, push them out, turn them, freeze them in mid-air and throw them, with the physgun's own buttons, and they move the way a held ship moves.

Needs [Camafy](https://github.com/Camawama/Camafy) 0.1.93 or later (below 0.2) on both sides. Does nothing until VMod is installed (built against VMod 1.9.1; the parts it uses are the same in 1.7.1 to 1.9.0). The server does the work: a client without the mod can join (it sees no beam to held entities and draws them upright), a client with it can join a server without it; server and client with the mod need the same version. GPL-3.0.

## Install

The jar, Camafy and VMod (with Valkyrien Skies) into `mods`. Config: `serverconfig/physgununbound-server.toml` per world, `config/physgununbound-client.toml` on the client.

## Controls

VMod's physgun controls, nothing new to learn:

| Input (physgun in the main hand) | On an entity |
|---|---|
| Hold **left mouse** on an entity | Pick it up at the point you aimed at; it follows your view at that distance. |
| **Mouse wheel** while holding | Push it out or pull it in, a block a notch (`minDistance` to `maxDistance`). |
| Hold **E** and move the mouse | Turn it every way, as a held ship turns; its near side follows the mouse (`rotation.invertMouseX` / `invertMouseY` give VMod's own sense back per axis, for ships too). Looking up and down tips it with your view (`followViewPitch`). Let go and it rolls back upright (`rotation.returnTicks`). |
| **Right click** (or middle click) while holding | Freeze it where it is and let go: it hangs in the air, turned as you held it, with no AI and no gravity until unfrozen. |
| **R** with the left button up, aiming at a frozen entity | Unfreeze it. Grabbing a frozen entity unfreezes it too and carries on from its turn. |
| Let go of **left mouse** | It keeps the speed it had: a swing throws it. |

Seeking works as VMod's does: an entity in front of a ship block is picked up; with nothing in front, VMod picks up the ship.

## What it picks up

Anything with a body, from any mod, unless it is on the list below: mobs, items, experience orbs, boats, minecarts (lifted off the rail), falling blocks, primed TNT, armor stands, end crystals, modded vehicles, other players, and projectiles in flight (arrows, tridents, snowballs, pearls, potions, fireballs, wither skulls, shulker bullets, fireworks and modded ones built on those: held, they stop flying; let go, they fly on with the throw). Aiming at something that rides something lifts the whole stack. A mob on a Valkyrien Skies deck is picked up and the ship stops carrying it.

Never: the holder and whatever carries them; spectators; hanging entities (item frames, paintings, lead knots); a stuck arrow; sleeping mobs and players; entities that are part of a ship; anything another mod scripts the whole physics of (every aspect of Camafy's `PhysicsOwnership`: a kart in an MKW race, MKW's hazards); anything Gravity Unbound anchors to a surface; anything a minigame protects (`MatchPolicies.canHarm`), and nothing at all where the host has switched the physgun off for the holder (`MatchPolicies.mayUse(holder, "physgununbound:physgun")`, Game Start's per-game rule); types in `#physgununbound:ungrabbable` or the `ungrabbable` config list.

The tag is `data/physgununbound/tags/entity_types/ungrabbable.json` (the ender dragon; markers, displays and interaction boxes; item frames, paintings, lead knots; fishing bobbers and eyes of ender; Create's contraptions, trains, seats and glue); a datapack adds ids with a file of the same name, `{"id": "somemod:thing", "required": false}` for a mod that may be absent. `#physgununbound:billboards` names other mods' renderers that face the camera, which are never drawn turned.

**Players** are picked up only by staff with the permission `physgununbound.grab.players` (operators have it), or by anyone within `playerRange` when `playersCanBePickedUp` is on (off by default), and only where every minigame host allows it. A held player is moved by their own client, is not kicked for flying, builds up no fall damage, and can't be frozen.

## How a held entity moves

The same spring and damper VMod's `PhysgunController` uses on ships (its `PCONST` and `DCONST` from VMod's server config), three 1/60 s steps a tick, through the entity's own collision code (walls and ship hulls stop it), up to `maxSpeed`. Its own movement is paused while held (it doesn't walk, fall or drift; a creeper still fuses). What its own renderer can show of the turn goes into the entity (its heading), the rest is drawn by clients with the mod about its centre; the hitbox never turns. A frozen entity keeps its turn through saves.

In a shrunk world (VS Genesis' Great Unknown, 1/16 size, or any size mod) the physgun's lengths are the holder's own (`scaleWithHolder`): distances, the wheel's notch, the top speed and the beams' thickness, for entities and for ships held through VMod.

A hold ends when the holder lets go, logs out, dies, changes dimension, puts the physgun away or turns spectator, and when the entity dies, is removed or unloaded, changes dimension, starts riding something or is taken by a player's steering. Every hold ends before the server saves; after a crash an entity still marked `physgununbound.held` gets its gravity back when it loads. Frozen entities carry the entity tags `physgununbound.frozen` (and `.had_no_gravity` / `.had_no_ai`), and only entities with that tag are ever unfrozen.

## Compatibility

- **VMod:** one mixin reads the physgun's buttons where VMod's own handler does (`PlayerPhysgunState.fromPkt`), one hands VMod's physgun messages to the server thread (`[vmod] messagesOnServerThread`: VMod's own R ray-cast on the network thread could wait for a chunk under its lock while the server thread waited for the same lock, and the server froze for good), one client mixin makes the rotate drag follow the mouse's sense, one draws VMod's beam at the holder's size. A held ship that no longer exists is let go before VMod's handler reads it (its `!!` lookup disconnected the holder). If a VMod update changes what these name, the server logs one line at start and the addon does nothing; VMod keeps working.
- **Valkyrien Skies**, through Camafy only (`Ships.clip`, `ShipEntities.letGo`, ship-hull collisions through VS's hook). **Gravity Unbound:** the hold works in world axes whatever frame the entity has (`Gravity.worldToMovement`, `Gravity.setWorldVelocity`). **Full Stop:** a held entity is claimed for every physics aspect, so nothing hurts it while held; a throw into a wall counts afterwards. **Pehkui:** held entities move the real distance (`EntityScale`).
- Vanilla mixins: `Entity.move` (a held or frozen entity's own move is skipped), the projectile ticks (cut to `baseTick` while held or frozen), `AbstractArrow.inGround`, `ServerGamePacketListenerImpl.tick` (the flying-kick counters), `EntityRenderDispatcher.render` (the turned model and its oval shadow, Camafy's `BlobShadow`).

## Configuration

`serverconfig/physgununbound-server.toml`, section `physgun`:

| Key | Default | What it does |
|---|---|---|
| `enabled` | `true` | Whether the physgun picks up entities at all. |
| `playersCanBePickedUp` | `false` | Whether anyone may pick up players (and what a player rides). Off, only staff with `physgununbound.grab.players`. |
| `range`, `playerRange` | `100`, `16` | How far away an entity, or a player with the switch above, can be picked up. Staff reach players at `range`. |
| `minDistance`, `maxDistance` | `1`, `128` | The closest an entity can be pulled in and the farthest pushed out. |
| `maxSpeed` | `70` | The fastest a held entity moves, and so the fastest throw, in blocks a second. |
| `fallbackSpring`, `fallbackDamping` | `160`, `20` | The hold's constants when VMod's own can't be read. |
| `followViewPitch` | `true` | A held entity tips with the holder's view. |
| `scaleWithHolder` | `true` | The physgun's lengths follow the holder's size (a 1/16 player: 1/16 of everything). |
| `ungrabbable` | `["#physgununbound:ungrabbable"]` | Entity ids, `#tags`, wildcards (`create:*`) or `/regex/` never picked up. |

Section `vmod`: `messagesOnServerThread` (`true`; `-Dphysgununbound.vmodMessagesOnServerThread=true|false` overrides it).

`config/physgununbound-client.toml`, section `rotation`: `invertMouseX`, `invertMouseY` (`false`; `true` is VMod's own sense), `returnTicks` (`10`; how long a let-go entity takes to roll upright, `0` snaps).

## Permissions

`physgununbound.grab.players` (level 2 by default, through Camafy's `permission.Permissions`; `/camafy permissions` lists it). No commands.

## Building and testing

```
./gradlew build                        # build/libs/physgununbound-<version>.jar (after Camafy's publishToMavenLocal)
./gradlew runGameTestServer            # the gametests of the hold itself, no VMod needed
./gradlew runGameTestServer -Pvmod     # plus the tests against the real VMod, VS, Kotlin for Forge and Architectury
```

Java 17, Forge 1.20.1. The gametest world is flat and fresh each run (`run-gametest`); a jar built with `-Pvmod` would carry the VMod tests, so `jar` refuses the flag. The build checks the jar holds its mixin refmap. In-game checks: `TESTING_CHECKLIST.md`.

## Known limits

- The turn is drawn, not physical: a held entity's hitbox stays upright, so a tipped cow pushed into a wall stops where its upright box does.
- A held vehicle a player drives is moved by that player's client, which applies its own physics on top; players and driven vehicles aren't turned.
- A modded projectile that moves itself outside the vanilla projectile ticks keeps flying while held: tag it ungrabbable.
- A held player without the mod on their client is steered from positions that arrive a ping late.

## Licence

GPL-3.0 (`LICENSE.txt`), as Camafy.
