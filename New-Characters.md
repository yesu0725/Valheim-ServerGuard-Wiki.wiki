# New Characters

*New in 2.6.0, off by default.* Stop players bringing items and skills from other worlds into your server. Players must join with a **brand-new character**, or with a character your server already knew. Every character that gets in is **sealed** to your server from then on.

Valheim keeps characters on the player's own computer, so a character can visit a single-player world (or another server), fill its bags, raise its skills and come back. Nothing in the game tells a sword made on your server from one made somewhere else. This rule closes that gap: each character starts from a point the server has seen, and from then on only what it gains here counts.

Players need ServerGuard 2.6.0 on their game.

## Turning it on

In `conf/settings.yaml` (or on the [Watch Page](Watch-Page): Config → Settings → New characters):

```yaml
requireFreshCharacter: true
freshCharacterMode: audit      # start here, see below
sealSkills: true               # optional: seal skill levels too
```

`enableInventorySeal` must be on (it is by default).

## Who gets in

When a player joins, ServerGuard reads their character file and decides:

| The character is... | What happens |
|---|---|
| **New**: never spawned anywhere, no record of any world | Let in. Sealed from an **empty inventory** (and no skills, with `sealSkills`). Anything it carries in is removed. A new player also gets the [starter kit](#starter-kit). |
| **Existing**: registered on your server when you first switched the rule on, *and* its character file has a record of your world | Let in. Sealed with **what it carries at that join**. The player doesn't have to do anything. |
| **Anything else** (a character played somewhere else, or a new player using an old character) | Refused. The player sees `freshCharacterMessage` on the connection-failed screen: *"This server needs a new character. Create a new character and join with it straight away, without playing it anywhere else first."* |

- **Owners** are never checked or sealed.
- **Moderators** are checked like players, but any of their characters with a record of your world counts as existing. ServerGuard stops registering a player's characters once they become a moderator, so this check covers characters made since.
- "Registered when you first switched the rule on" means `registrations.yaml` at that moment: every character that has joined your server. That list is saved in `conf/seals.yaml` (`knownCharacters`). Switching the rule off and on again takes it again.
- A refused character is taken back out of `registrations.yaml`, so it doesn't use up one of the player's `characterLimit` slots.
- Order at the door: bans first, then the [whitelist](Whitelist), then this rule. A player who isn't whitelisted sees the whitelist message, never this one.

## Audit first

`freshCharacterMode: audit` (the default) **refuses nobody and removes nothing**. Instead, the admin channel gets what *would* have happened:

- `🔍 [audit] Ragnar (Ragnar) would be refused by the new-character rule - not a new character (played in 2 world(s)).`
- `🔍 [audit] Ragnar (Ragnar) would lose 1 item type(s) from another world: SwordIron q3 (with item data)`

Run it for a few days. A report you can't explain is a false alarm worth knowing about before you enforce. One example is a mod that rewrites item data when a player logs in; see [Item data](#item-data-epicloot-and-friends). When the reports look right, set `freshCharacterMode: enforce`.

Characters that would have been refused during the audit are marked *flagged*. They are judged again the first time they join under `enforce`.

**Running ServerCharacters at the same time works.** ServerGuard reads the character after ServerCharacters has put the server's copy in place. While ServerCharacters runs, nothing smuggled can reach the seal, so any audit report is a false alarm. That makes it a clean test before you rely on ServerGuard alone. Keep only one starter kit on (ServerCharacters' player template *or* ours).

## The seal

Every accepted character is sealed (the [inventory seal](Admin-Commands) from 2.2). ServerGuard keeps the last inventory each character had on your server, and on every join removes anything beyond it. With `sealSkills`, it also keeps the character's skill levels (whole levels) and lowers any skill above the record.

- The record follows the character within seconds: picking things up, crafting, using things up, levelling up, dying.
- Removed items and lowered skills are listed in the admin channel, so you can give back anything taken by mistake (e.g. items picked up in the last seconds before a server crash).
- `sg seal show <steamid>` lists each character's record, skills, and whether it is *new*, *existing* or *flagged*.

### Item data (EpicLoot and friends)

The seal tells items apart by their **item data** as well: EpicLoot rarity and enchantments, backpack contents, anything a mod stores on an item. A plain Iron Sword kept here can't be swapped for an enchanted one made elsewhere. Enchanting or re-rolling on your server is recorded like any other change.

If an audit shows a mod changing an item's data at login (the same item reported again and again), put that data's key in `sealIgnoredItemData` (a trailing `*` matches any ending) and the seal stops comparing it.

## Starter kit

```yaml
starterKitEnabled: true
starterKit:
- Club:1
- Torch:1
- CookedMeat:5
- ArmorRagsChest:1
- ArmorRagsLegs:1
```

A new player's first new character gets the kit a few seconds after spawning, and it becomes part of its sealed inventory. It is given **once per account**. Players who were already on your server don't get it for a second character. Entries are `Prefab:count` or `Prefab:count:quality`; modded items work with their prefab names. An unknown name is skipped and posted to the admin channel. Vanilla Valheim gives a new character nothing, so the kit is a gift, not a replacement.

## Commands

| Command | What it does |
|---|---|
| `sg seal` | The rule's status and every sealed account. |
| `sg seal show <steamid>` | Each character's sealed items and skills. |
| `sg seal remove <steamid>` | Lift the seal and **exempt** the player from the rule (otherwise they'd be sealed again at their next join). |
| `sg seal exempt` / `sg seal unexempt <steamid>` | List exempt players / put one back under the rule. |

`sg seal clear` and a mod's *unseal all* (Blót's Ragnarök) lift manual seals only; players the rule sealed stay sealed.

## Limits

- The check runs in the player's game, like every client-side rule; mod attestation (`requireCompanion`, `requireHmac`) is what stops a tampered game. With `requireCompanion: false`, a player without ServerGuard is never checked.
- Items gained in the last seconds before a server crash may be missing from the record and removed at the next join (the admin post lists them).
- Only the main inventory is sealed. A mod that keeps items in a separate inventory (not inside an item) is not covered.
- Items a character carried before you switched the rule on stay.
