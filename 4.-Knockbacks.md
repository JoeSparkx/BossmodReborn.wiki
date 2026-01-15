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

# Advanced Knockback Mechanics

This page covers two very common combined mechanics:
- Knockback + Towers
- Knockback + Spreads

These appear frequently in trials, raids, and savage encounters and are a major source of wipes if misread.

---

## Knockback + Towers

### Pattern

- Boss casts a knockback ability
- Towers appear on the arena
- Players must be knocked into towers to soak them
- Missing a tower usually causes a wipe

### Components Used

- `SimpleKnockbacks`
- `Towers`

### Example

```csharp
class Knockback(BossModule module)
    : Components.SimpleKnockbacks(module, ActionID.MakeSpell(AID.Knockback), 15)
{
}

class Towers(BossModule module)
    : Components.Towers(module, ActionID.MakeSpell(AID.Tower), 6)
{
}
```

### State Machine Activation

```csharp
TrivialPhase()
    .ActivateOnEnter<Knockback>()
    .ActivateOnEnter<Towers>();
```

### What this tells BossMod

- When the boss casts `Knockback`, push players 15 yalms
- Towers appear and must be soaked
- The knockback arrows help players aim into towers

### Common mistakes

- Forgetting to activate both components
- Wrong knockback distance (players overshoot towers)
- Wrong tower radius
- Towers spawning before knockback but activating too late

---

## Knockback + Spreads

### Pattern

- Boss applies spread markers
- Boss casts a knockback
- Players must spread first, then be knocked into safe positions

### Components Used

- `SimpleKnockbacks`
- `SpreadFromCastTargets` or `SpreadFromIcon`

### Example (cast-based spread)

```csharp
class Knockback(BossModule module)
    : Components.SimpleKnockbacks(module, ActionID.MakeSpell(AID.Knockback), 20)
{
}

class Spread(BossModule module)
    : Components.SpreadFromCastTargets(module, ActionID.MakeSpell(AID.Spread), 5)
{
}
```

### Example (icon-based spread)

```csharp
class Spread(BossModule module)
    : SpreadFromIcon(module, (uint)IconID.Spread, (uint)AID.SpreadExplosion, 5, 0)
{
}
```

### State Machine Activation

```csharp
TrivialPhase()
    .ActivateOnEnter<Knockback>()
    .ActivateOnEnter<Spread>();
```

### What this tells BossMod

- Players must spread for the marker
- Then be knocked into their final positions
- BossMod shows both spread circles and knockback arrows

### Common mistakes

- Using cast spreads when the mechanic is icon-based
- Wrong activation timing (spread appears too late)
- Knockback distance pushes players into each other
- Forgetting wall handling

---

## Final Notes

Combined mechanics should always be tested carefully in replays.
Small distance errors can completely change the mechanic outcome.

When in doubt:
- Slow down the replay
- Watch player movement frame-by-frame
- Adjust distances until landing positions match the real fight

