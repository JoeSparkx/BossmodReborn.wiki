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

## How to choose the right component

Ask yourself:

- Is the AOE centered on the boss? → `SimpleAOEs` or `GenericAOEs`  
- Is the AOE placed on the floor? → `SimpledAOEs` or `GenericAOEs` 
- Is it attached to players? → `SpreadFromCastTargets` or `SpreadFromIcon`
- Do players stack? → `StackWithCastTargets` or `StackWithIcon`
- Is it a tether? → `Tethers`  
- is it a Knockback? → `SimpleKnockbacks`  

Most mechanics are just combinations of these building blocks.


