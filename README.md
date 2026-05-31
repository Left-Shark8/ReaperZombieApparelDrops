# ReaperZombieApparelDrops

RocketMod plugin for Unturned.

## What It Does

- Watches for player damage against zombies.
- After a short delay, checks whether that zombie died.
- Rolls a configured drop chance.
- If the roll succeeds, drops one weighted random apparel/tactical item near the zombie corpse.
- Can optionally restrict drops by nearby map location names.
- Can optionally broadcast rare drops.

The current live config has location matching disabled, so drops can happen anywhere.

## Commands

None.

## Install

Drag the included `Plugins` folder into the server's `Rocket` folder.

```text
Rocket/
  Plugins/
    ReaperZombieApparelDrops.dll
    ReaperZombieApparelDrops/
      ReaperZombieApparelDrops.configuration.xml
      ReaperZombieApparelDrops.en.translation.xml
```

No extra `Libraries` DLLs are required beyond normal Rocket/Unturned server libraries.

## Current Server Config

- `Enabled`: true
- `DropChancePercent`: 25
- `DropDelaySeconds`: 0.15
- `DropRadius`: 1.5
- `RequireLocationMatch`: false
- `BroadcastRareDrops`: false

The loot table is configured in `ReaperZombieApparelDrops.configuration.xml` under `<Drops>`. Higher `Weight` means the item is more common.

