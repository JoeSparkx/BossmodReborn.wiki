# Attack Types

This page explains the most common boss attack patterns and which component type to use for each one.

When building a boss module, almost every mechanic falls into one of these categories.

If you can recognise the pattern in the replay, you can usually implement it in a few lines of code.

---

# How to identify an attack type

In Replay Manager, look for:

- A cast bar on the boss or add  
- A ground telegraph  
- A debuff applied to players  
- A tether between actors  
- A delayed explosion or line attack  

Then match what you see to one of the patterns below.

---

# Self-targeted AOEs

### Pattern
- Boss casts an ability
- A telegraph appears centered on the boss
- Players must move away

### Examples
- Point-blank circles
- Donut AOEs
- Cones
- Cleaves

### Component

[Components.SelfTargetedAOEs](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/GenericAOEs.cs#L68)

```csharp
class GroundAoe(BossModule module)
    : Components.SimpleAOEs(module, ActionID.MakeSpell(AID.GroundAoe), new AOEShapeCircle(6))
{
}
```

### When to use `SimpleAOEs`

Use `SimpleAOEs` when:

- The boss casts an ability  
- A ground circle appears  
- It explodes after the cast finishes  
- No special targeting logic is required  

This is the most common pattern for:

- Dungeon floor circles  
- Trial raidwides with ground markers  
- Add explosions  

# Player-targeted AOEs (spreads)
### Pattern
- Several players get marked
- Each player drops a personal AOE
- Players must spread out

# Component
[Components.SpreadFromCastTargets](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/StackSpread.cs#L615)
```csharp
class Spread(BossModule module)
    : Components.SpreadFromCastTargets(module, ActionID.MakeSpell(AID.Spread), 5)
{
}
```
# Stack markers
### Pattern

- One player is marked
- Other players must stack on them
- Shared damage

### Component
[Components.StackWithCastTargets](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/StackSpread.cs#L619)

```csharp
class Stack(BossModule module)
    : Components.StackWithCastTargets(module, ActionID.MakeSpell(AID.Stack), 6)
{
}

```
---

# Icon-based spreads and stacks

Many encounters do not use cast targets for spreads and stacks.  
Instead, the game assigns **status icons** to players.

In these cases, you should use the icon-based components.

---

## Spread from icon

### Pattern

- One or more players receive a mechanic icon
- Each marked player drops a personal AOE
- Players must spread out

### Component
[Components.SpreadFromIcon](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/StackSpread.cs#L719)
###Constructor
```csharp
public class SpreadFromIcon(BossModule module, uint icon, uint aid, float radius, double activationDelay)

```
### Example
```csharp
class Spread(BossModule module)
    : SpreadFromIcon(module, (uint)IconID.Spread, (uint)AID.SpreadExplosion, 5, 0)
{
}

```
### When to use

Use this when:
- There is no cast target
- The mechanic is assigned via an icon
- The explosion happens after a short delay
---
# Stack with icon
### Pattern

- One player receives a stack icon
- Other players must stack on them
- Shared damage

Component
[Components.StackWithIcon](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/StackSpread.cs#L724)
### Example
```csharp
class Stack(BossModule module)
    : StackWithIcon(module, (uint)IconID.Stack, (uint)AID.StackExplosion, 6, 0)
{
}
```
### When to use

Use this when:
- The mechanic is applied via an icon
- There is no visible cast bar
- Players must group on the marked target

# Why icon-based components exist

Some mechanics never appear as cast targets in the replay.
Instead, the game assigns responsibility via icons.

If your spread or stack is not triggering with:

- SpreadFromCastTargets
- StackWithCastTargets

Then check the Icons tab in Replay Manager.
If you see an icon being applied, you want the icon-based versions.

### Common mistakes

- Using cast-target spreads when the mechanic is icon-based
- Using icon stacks without providing the explosion AID
- Wrong icon ID (nothing triggers)
- Wrong activation delay (mechanic appears too early or too late)
---
# Tankbusters
Pattern
- Heavy single-target damage
- Usually on main tank
- Often cleaves or hits in a line
### Components
[Components.SingleTargetCast](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/UnavoidableDamage.cs#L159)
[Components.Cleave](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/Cleave.cs#L7)
### Example
```Csharp
class Tankbuster(BossModule module)
    : Components.SingleTargetCast(module, ActionID.MakeSpell(AID.Tankbuster))
{
}
```
---
# Tethers
### Pattern
- A visible tether connects two actors
- Often requires players to move apart or together
### Component
[Components.Tethers](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/Tethers.cs)
### Example
```csharp
class Chain(BossModule module)
    : Components.Tethers(module, (uint)TetherID.Chain)
{
}
```
---
# Towers
### Pattern
- Circles appear on the ground
- Must be soaked by players
- Often explode if unsoaked
### Component
[Components.Towers](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/Towers.cs)
---
# Line attacks
### Pattern
- Long rectangular telegraph
- Often rotates or sweeps
### Component
[Components.SimpleAOEs with AOEShapeRect](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/GenericAOEs.cs#L68)
---
---

# Knockbacks and pulls

Knockbacks move players automatically when a mechanic resolves.  
They can push players away from a source, pull them in, or move them in a specific direction.

BossMod provides a generic knockback system that handles:
- Distance calculation
- Direction
- Walls and arena bounds
- Immunities (Surecast, Arm's Length, etc)

---

## Common knockback patterns

### Pattern

- Boss casts an ability
- Players are forcibly moved
- Often combined with AOEs, walls, or hazards

---

## Simple knockbacks (most common)

### Pattern

- Boss casts an ability
- All players in range are knocked back a fixed distance

### Component
[SimpleKnockbacks](https://github.com/FFXIV-CombatReborn/BossmodReborn/blob/main/BossMod/Components/Knockback.cs)
```csharp
class Knockback(BossModule module)
    : Components.SimpleKnockbacks(module, ActionID.MakeSpell(AID.Knockback), 15)
{
}
```
### This means:
- When the boss casts `Knockback`
- Players are pushed 15 yalms away from the cast location

### Knockback directions
BossMod supports several knockback directions via GenericKnockback.Kind:
```csharp
Kind.AwayFromOrigin   // standard knockback (away from source)
Kind.TowardsOrigin   // pull-in (attract)
Kind.DirForward      // directional knockback (boss facing direction)
Kind.DirBackward     // backward relative to boss facing
Kind.DirLeft         // left relative to boss facing
Kind.DirRight        // right relative to boss facing
```
### Directional knockbacks
Some mechanics knock players in the direction the boss is facing.
Example — knock players forward from boss
```csharp
class ForwardKnockback(BossModule module)
    : Components.SimpleKnockbacks(
        module,
        ActionID.MakeSpell(AID.ForwardKnockback),
        20,
        kind: GenericKnockback.Kind.DirForward
    )
{
}
```
This means:
- When the boss casts `ForwardKnockback`
- Players are knocked 20 yalms forward from the boss’s facing direction

---
# Pulls (attract mechanics)
Some mechanics pull players toward a source instead of pushing them away.
Example — pull players into the boss
```cSharp
class PullIn(BossModule module)
    : Components.SimpleKnockbacks(
        module,
        ActionID.MakeSpell(AID.PullIn),
        15,
        kind: GenericKnockback.Kind.TowardsOrigin
    )
{
}
```
This means:
- When the boss casts `PullIn`
- Players are dragged toward the boss by 15 yalms
---
# Knockbacks with AOEs
Some knockbacks only apply if the player is inside an AOE.
Example — knockback inside a circle
```csharp
class AoeKnockback(BossModule module)
    : Components.SimpleKnockbacks(
        module,
        ActionID.MakeSpell(AID.AoeKnockback),
        15,
        shape: new AOEShapeCircle(10)
    )
{
}
```
This means:
- Only players inside the circle get knocked back
---
# Walls and arena limits
You can control how knockbacks interact with walls:
```csharp 
stopAtWall: true      // stop player at arena wall - change to false if there is no physical wall and going outside the boundaries would be lethal
stopAfterWall: true   // allow movement but clamp after wall
```
### Example
```csharp
class WallKnockback(BossModule module)
    : Components.SimpleKnockbacks(
        module,
        ActionID.MakeSpell(AID.WallKnockback),
        30,
        stopAtWall: true
    )
{
}
```
---
# How to identify a knockback in Replay Manager

Look for:
- Sudden forced player movement
- Players sliding without input
- A cast immediately followed by displacement
- Often paired with a raidwide or arena hazard
- If players move without control, it is almost always a knockback mechanic.

# Common mistakes
- Forgetting to activate the knockback component
- Using AwayFromOrigin when the mechanic is directional
- Forgetting wall handling (players get knocked into death walls)
- Forgetting pull mechanics use TowardsOrigin
- Using AOEs when the knockback is global
---
## Summary

| Mechanic | Component |
|---------|------------|
| Standard knockback | `SimpleKnockbacks` |
| Pull-in | `SimpleKnockbacks` with `TowardsOrigin` |
| Directional knockback | `SimpleKnockbacks` with `DirForward` / `DirLeft` / `DirRight` |
| AOE knockback | `SimpleKnockbacks` with `AOEShape` |
| Wall-limited knockback | `SimpleKnockbacks` with `stopAtWall` |
---
## How to choose the right component

Ask yourself:

- Is the AOE centered on the boss? → `SimpleAOEs` or `GenericAOEs`  
- Is the AOE placed on the floor? → `SimpledAOEs` or `GenericAOEs` 
- Is it attached to players? → `SpreadFromCastTargets` or `SpreadFromIcon`
- Do players stack? → `StackWithCastTargets` or `StackWithIcon`
- Is it a tether? → `Tethers`  
- is it a Knockback? → `SimpleKnockbacks`  

Most mechanics are just combinations of these building blocks.

