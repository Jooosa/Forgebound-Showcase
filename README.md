# Forgebound

**Multiplayer blacksmith RPG · Roblox · In development**

![Two giant smiths guard the illuminated Great Door in the snowy cliffs of Frosthold](frosthold.jpg)

*Frosthold's Great Door, captured in Roblox Studio.*

In Forgebound, the first challenge is making the weapon you’ll take into battle. Mine ore, work the bellows, hammer the blade to shape, quench it and sharpen the edge. At the grinding wheel, every second spent on a dull spot brings the blade closer to overheating.

**My role** — I direct the game design and visual style, set gameplay requirements and review builds through playtesting. I use Codex and Claude to help implement systems, iterate on models and run tests.

**Tools** — Roblox Studio, Luau, Blender and Python.

## Designing a shared workshop

Frosthold’s Masters’ Hall has three public anvils and five trials. Each trial isolates one skill. In the Trial of Fire, the player has to bring a steel dagger to full heat in one breath. In the Trial of Edge, they have seven seconds to find and sharpen the dullest spots without burning the edge.

The reward is a pattern players can etch onto their weapons. A distinctive blade shows what its maker has mastered without giving an experienced player another damage bonus.

![Third-person playtest showing the player and forging stations in the Masters’ Hall](masters-hall.jpg)

*Inside the Masters’ Hall during a local playtest.*

## When two players are both too polite

A rule meant to keep one smith from monopolizing the last anvil could leave it empty. After three turns, a smith would yield to another waiting player. When both smiths had just finished three turns, each could end up waiting for the other.

The fix was to check whether the other smith could actually take the turn. The server decides who gets the anvil and verifies each trial before awarding experience.

| Local multiplayer test | Observed result |
| --- | --- |
| Two smiths finish three turns each, with two anvils marked busy | One claimed the last anvil. The other saw the busy prompt. |
| Two smiths complete the Trial of Fire simultaneously | Both scored 100% and earned 340 XP each. Repeating the trial gave no duplicate first-win reward. |
| A smith disconnects mid-trial | The station became available to the other player. |

These tests used two separate Roblox Studio clients with scripted inputs. The last-anvil scenario simulated occupancy at the other stations.

---

This repository is a portfolio case study. The game source, editable models and Roblox place files are private.
