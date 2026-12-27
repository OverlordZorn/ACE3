# Magazine data framework (CBA)

Status: concept only, nothing built. Parked on 2026-12-27; to be started once the current ACE projects are done.

## Goal

Attach data to a single magazine item by its magazine ID, and keep that data when the ID changes. Easy enough that other mods use it instead of making one class per item state.

## Problem

Every operation that re-creates items (for example `setUnitLoadout`) gives them new magazine IDs. Each addon with data on an ID then needs its own handling for each such operation.

| Addon | Item | Where the data lives | Wardrobe | Arsenal |
|---|---|---|---|---|
| intelitems | documents, notepad, photo | public namespace, `intelMap`: ID to intel index | handled | handled, see bug below |
| overheating | `ACE_SpareBarrel` | server only, `storedSpareBarrels`: ID to temperature, time, mass | handled | missing |
| vehiclelock | `ACE_key_customKeyMagazine` | public variable on the vehicle: list of whole `magazinesDetail` strings | missing | missing |

Found while reading the code, not tested in game:

- Swapping a uniform, vest or backpack in the arsenal should cool down every hot spare barrel and break custom vehicle keys.
- A wardrobe swap should break custom vehicle keys.
- The intel handler in the arsenal only compares IDs at open and close. Loading a saved loadout that contains a notepad moves the old note onto the new notepad.

## Concept

CBA holds two things, and the addon sees neither:

1. Identity map, always public: current ID to first ID. It only has entries for items that were re-created. No entry means the ID is its own first ID.
2. Data store: first ID to value. Public or local, chosen on each write.

Because data is stored under the first ID, an ID change only touches the identity map. A client can swap a vest, and the server still finds a temperature that only the server has.

### For addons with data (names are placeholders)

```sqf
[_magID, "ace_intelitems_index", _index, true] call CBA_fnc_setMagazineData; // true = public
[_magID, "ace_overheating_temp", _temp] call CBA_fnc_setMagazineData;        // local, here called on the server
private _temp = [_magID, "ace_overheating_temp", 0] call CBA_fnc_getMagazineData;
```

Public or local:

- Written rarely, read in action conditions: public (intel items, vehicle keys).
- Written often, read rarely: server only, sent on request (spare barrels).

### For code that re-creates items (wardrobe, arsenal)

```sqf
private _snapshot = [_unit] call CBA_fnc_snapshotMagazineIDs;
_unit setUnitLoadout _loadout;
[_unit, _snapshot] call CBA_fnc_resolveMagazineIDs;
```

Only when the items are the same ones afterwards. When items are replaced, do nothing and they start fresh. So `CBA_fnc_setLoadout` must not do this on its own.

- Wardrobe swap, container swap in the arsenal: keep.
- Loading a saved loadout, removing and re-adding an item: fresh.

### Implementation notes

- Mark tracked classes with a `CfgMagazines` flag, so a snapshot only looks at those.
- Take the snapshot with `magazinesAmmoFull` (returns ID and creator since 2.08). `CBA_fnc_getMagazineIndex` matches on the localized display name.
- Pair old and new IDs by class, ammo count and location where possible, not by position alone.
- When an item is re-created again, point the new entry at the first ID and delete the old entry.

## Decisions

- Agreed (Zorn): build it, but later.
- Agreed (Zorn): CBA also stores the data, to keep it simple for the user.
- Zorn's idea: spare barrels in the arsenal should behave like partial magazines. By the code, those stay partial on a container swap and are full after loading a saved loadout. For barrels: keep the temperature, or start cool.
- Recommended, still open: build it as a CBA branch in its own worktree. Fallback is `ace_common`, if the CBA maintainers decline.

## Test first

The design depends on these:

1. Does the magazine order stay the same across `setUnitLoadout`? If not, identical items cannot be paired reliably.
2. Does the engine ever reuse a magazine ID within a mission? If so, old data can show up on a new item.

Also to check: does an item keep its ID when it is dropped, picked up or handed to another player, and is the ID the same on every machine?

## Known limits

- The engine has no event for an ID change. A plain `setUnitLoadout` in a mission or another mod still loses the data.
- The engine does not report that a magazine is gone. Entries stay until the mission ends unless the addon clears them.
- Clients cannot read server-only data directly; that still needs a request to the server.

## Order of work

1. In-game test of the two points above.
2. CBA: the functions, tests and documentation.
3. ACE, after the CBA release: move intelitems, overheating and vehiclelock over (vehiclelock has to store IDs instead of `magazinesDetail` strings), then remove the special handling in wardrobe and in the intelitems arsenal handler.

## Where to look in ACE

- `addons/wardrobe/functions/fnc_replaceContainer.sqf`, `addons/wardrobe/ACE_Wardrobe_Exceptions.hpp`
- `addons/intelitems/XEH_preInit.sqf`
- `addons/overheating/functions/fnc_loadCoolestSpareBarrel.sqf`, `fnc_updateSpareBarrelsTemperaturesThread.sqf`
- `addons/vehiclelock/functions/fnc_addKeyForVehicle.sqf`, `fnc_hasKeyForVehicle.sqf`
- `addons/arsenal/functions/fnc_onSelChangedLeft.sqf` (container swap), `fnc_buttonLoadoutsLoad.sqf` (saved loadout)
