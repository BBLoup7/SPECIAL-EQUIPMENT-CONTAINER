# Special Equipment Container

A small, hardened case for the gadgets that live in your special slots. It takes **2x2** in your inventory, holds **3x3 (9 items)** inside, and can ride in a **special slot** itself, so one slot can carry up to nine pieces of special equipment.

- **Version:** 1.0.0
- **SPT:** 4.1.x
- **Type:** server mod + client plugin (both required)

---

## Features

### The case
| | |
|---|---|
| Inventory size | 2x2 |
| Internal storage | 3x3 (9 slots) |
| Weight | 0.9 kg (configurable) |
| Fits in | Special slots, stash, backpack, rig, pockets: anywhere a container is allowed |
| Price | 750,000 ₽ (configurable) |
| Sold by | Mechanic, loyalty level 1, unlimited stock (configurable) |
| Flea market | Yes, can be listed |
| Handbook | Gear > Storage containers |

### What fits inside
Anything a special slot accepts, except flares and surgical kits. In vanilla that is:

- **Quest gadgets:** MS2000 Marker, WI-FI Camera, Radio transmitter, Signal Jammer, "The Eye" mortar strike signaling device, Tripwire installation kit, planting kits
- **Navigation:** compasses, rangefinders, plan maps (Customs, Factory, Interchange, Shoreline, Health Resort, Woods)
- **Tools and misc:** Leatherman Multitool, Paracord, BBQ-S43 gas torch, Valve handwheel
- **Others:** Cultist amulet, Mark of the Unknown

**Not allowed:** signal pistol, RSP-30 / ROP-30 flare cartridges, 26x75 flares, Surv12 and CMS surgical kits. The case can't hold another case either.

Special-slot items added by other mods are picked up automatically when the server starts, as long as they aren't weapons, ammo or medical items.

### Custom 3D model
The case has its own model, made in Blender: a dark padded case with corner bumpers, a carry handle, straps and buckles, a zipper with orange pulls, a "SPECIAL EQUIPMENT CONTAINER" label and a status LED. It shows in the inspect window, on the ground when dropped, and as a custom inventory icon.

### Stays closed in the special slot
Normally a container in a special slot has its grid laid out inline, like a rig. This case stays closed in the slot. Open it whenever you want by double-clicking it or choosing **Open**, just like a case in your backpack.

---

## Installation

1. Extract the archive into your SPT game folder (the folder that contains `EscapeFromTarkov.exe`).
2. Check that you now have:
   ```
   <SPT server folder>\user\mods\SpecialEquipmentContainer\
       SpecialEquipmentContainer.dll
       config.json
       bundles.json
       bundles\...\item_container_special_equipment.bundle
   BepInEx\plugins\SpecialEquipmentContainer\
       SpecialEquipmentContainer.Client.dll
       icon.png
   ```
   The archive uses the `SPT_Runtime\user\mods` layout. If your server folder is named differently (for example `SPT\user\mods`), move the `SpecialEquipmentContainer` folder into your own `user\mods`.
3. Restart the server and the game.

When the server starts you should see:
```
[SpecialEquipmentContainer] Created the case, sold by Mechanic LL1 for 750,000 RUB.
[SpecialEquipmentContainer] NN kinds of special-slot item fit in the case. It fits N special slots.
```

## Uninstalling

Take the case out of your special slots, stash and gear first, then delete both `SpecialEquipmentContainer` folders. Profiles that still contain the case may have problems loading after the mod is removed.

---

## Configuration

Edit `user\mods\SpecialEquipmentContainer\config.json`, then restart the server.

```jsonc
{
  "Price": 750000,        // roubles: trader price, flea and handbook value
  "Weight": 0.9,          // kg
  "Trader": "Mechanic",   // Prapor, Therapist, Skier, Peacekeeper, Mechanic, Ragman, Jaeger, a trader id, or "" for none
  "LoyaltyLevel": 1       // 1-4
}
```

---

## Compatibility

- Works alongside mods that add new special-slot items (they're picked up automatically) and mods that add extra special slots to pockets.
- Item id: `673a5ec0c0a1a1ee5ec00001`. Use it with give commands or other mods.
- Uses its own model bundle with a unique internal name, so it doesn't conflict with the vanilla ammo case.

## Known limitations

- The model reuses the vanilla ammo case's collider and bullet-hit setup, resized to fit, so bullets treat it like a plastic case.
- Quest item placement (MS2000, WI-FI Camera) is expected to work while the item is inside the case, but if a quest won't let you place an item, take it out of the case first.
- Only an English name and description are included. Other languages fall back to English.

---

## Credits

- Model, textures and code: HardTrust
- Built for SPT 4.1. Licence: MIT
