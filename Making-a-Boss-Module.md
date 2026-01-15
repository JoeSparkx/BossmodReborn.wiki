[[Guides/Making-a-Module]]
# Making a Boss Module

This guide walks you through creating your first BossMod module from a replay.

By the end, you will:
- Have a working module skeleton
- Understand how to extract IDs from replays
- Know how to add mechanics using components
- Be able to test your work using the replay system

This is the core workflow used for almost every module in the project.

---

# Overview: How Boss Modules Are Built

Every boss module follows the same basic pattern:

1) Record a replay of the fight  
2) Inspect the replay to extract IDs and abilities  
3) Create a module class  
4) Define enums for boss actors and abilities  
5) Add mechanic components  
6) Activate them in a state machine  
7) Test using the replay  

Once you understand this loop, you can build almost any encounter.

---

# Step 1 — Record a replay

Before writing any code, you need a replay of the fight.

Make sure the replay captures:
- The full encounter
- All mechanics
- All phases (if applicable)

The replay system is your primary development tool.  
It allows you to scrub through the fight, inspect casts, targets, and timings.

Tip:
> If you miss a mechanic, you will need to re-record the fight.

---

# Step 2 — Open the replay in Replay Manager

Open Replay Manager and load your replay file.

Key areas you will use constantly:

### Timeline
Lets you scrub through the fight second by second.

### Party tab
Shows boss targets and helps identify the main boss actor.

### All Actors tab
Shows every entity in the fight, including adds.

### Analysis tab
This is where you generate:
- Module stubs
- Missing enum values
- Ability IDs

You will return to this screen repeatedly while developing.

---

# Step 3 — Identify the boss actor

Click the boss in the Party tab or All Actors tab.

You are looking for:
- The **Object ID (OID)**
- The **BNpc name ID**
- The **Zone ID**

These values define the identity of the encounter.

You will use them in your module metadata.

---

# Step 4 — Generate a module stub

In the Analysis tab:

1) Right click the boss actor
2) Select **Generate module stub**

This creates a ready-made module class with:
- BossModule definition
- OID enum
- Arena setup
- State machine skeleton

This is the fastest way to start a new module.

---

# Step 5 — Create your module class

Your module will live under:
```bash
BossMod/Modules/<Expansion>/<Zone>/<BossName>.cs
```

A minimal module looks like this:

```csharp
namespace BossMod.Expansion.ContentType.ContentName.BossName;

public enum OID : uint
{
    Boss = 0x0,
}



public enum AID : uint
{

}

class BossNameStates : StateMachineBuilder
{
    public BossNameStates(BossModule module) : base(module)
    {
        TrivialPhase()
            ;
    }
}

[ModuleInfo(BossModuleInfo.Maturity.WIP,
StatesType = typeof(Bossname),
ConfigType = null, // replace null with typeof(GuardianArkveldConfig) if applicable
ObjectIDType = typeof(OID),
ActionIDType = null, // replace null with typeof(AID) if applicable
StatusIDType = null, // replace null with typeof(SID) if applicable
TetherIDType = null, // replace null with typeof(TetherID) if applicable
IconIDType = typeof(IconID), // replace null with typeof(IconID) if applicable
PrimaryActorOID = (uint)OID.Boss,
Contributors = "",
Expansion = BossModuleInfo.Expansion.placeholder,
Category = BossModuleInfo.Category.Placeholder,
GroupType = BossModuleInfo.GroupType.CFC,
GroupID = x,
NameID = y,
[SkipLocalsInit]
```
## Step 6 — Define enums (OID, AID, etc)

Every module uses enums to identify:

- Boss actors (OID)  
- Abilities (AID)  
- Statuses (SID)  
- Tethers (TID)  

In Replay Manager:

- Right click **Ability Info** → **Generate missing enum values**  
- Rename entries to meaningful names  

Example:

```csharp
public enum AID : uint
{
    Tankbuster = 12345,
    Raidwide = 12346,
    Spread = 12347
}
```
## Step 7 — Add mechanics using components

Boss mechanics are implemented as **components**.

Each component represents one mechanic:

- AOEs  
- Tankbusters  
- Spreads  
- Stacks  
- Tethers  
- Towers  
- Adds  

Example: a simple circular AOE

```csharp
class BigAoe(BossModule module)
    : Components.SelfTargetedAOEs(module, ActionID.MakeSpell(AID.BigAoe), new AOEShapeCircle(8))
{
}
```
This means:

- When the boss casts `BigAoe`  
- Show a circular telegraph with radius 8  

---

## Step 8 — Activate components in the state machine

Components do nothing until they are activated.

In your state machine:
```charp
class MyBossStates : StateMachineBuilder
{
    public MyBossStates(BossModule module) : base(module)
    {
        TrivialPhase()
            .ActivateOnEnter<BigAoe>();
    }
}
```
This tells BossMod:

> When the fight starts, enable the BigAoe mechanic.

---

## Step 9 — Test using replay

Now load your replay again and enable your module.

Scrub to the cast:

- Confirm the telegraph appears  
- Check the shape, size, and timing  
- Adjust if needed  

This is an iterative loop:

- Add component  
- Test in replay  
- Refine  
- Repeat  

---

## Common mistakes

- Wrong AID value (no telegraph appears)  
- Component not activated in state machine  
- Wrong arena centre or bounds  
- Using wrong caster (add vs boss)  


