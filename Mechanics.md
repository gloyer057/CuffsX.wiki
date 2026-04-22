# ⚙️ Mechanics

---

## 🔗 Handcuff Types

| Type | Effect |
|---|---|
| **HANDS** | Blocks block interaction, item use, and attacking |
| **LEGS** | Sets movement speed to zero (player cannot walk or run) |

Both types can be applied to the same player simultaneously.

---

## 🔒 Applying Handcuffs

1. Hold a handcuff item (**Handcuffs (Hands)** or **Handcuffs (Legs)**) in your main hand
2. Right-click a player
3. A **timed progress bar** begins (3 seconds). Both the applier and the target see progress in the action bar
4. If the **target moves** during the process — the application is cancelled and the item is returned
5. Right-clicking the same target again during progress **cancels** the application

> If the target already has one type of cuffs, the second type can be applied **instantly** (no progress bar).

> ⛔ Cuffing is blocked if the target is inside an **FTB Chunks** claim that doesn't belong to the applier's team (requires FTB Chunks to be installed).

> ⛔ Cuffing is blocked if the target has the `cuffsx.bypass` permission.

---

## 🔓 Removing Handcuffs

1. Hold **empty hands** (no handcuff item in either hand)
2. Right-click a cuffed player
3. A **timed removal progress bar** begins (2 seconds)
4. Right-clicking again **cancels** the removal
5. On completion, the handcuff item is returned to the remover's inventory

The type removed is determined by **where you click** on the player:
- **Upper half** of the body → removes HANDS cuffs
- **Lower half** of the body → removes LEGS cuffs

If the targeted type is not present, the other type is tried automatically.

> Only a player who is **not cuffed themselves** can remove cuffs from others.

---

## 💥 Breaking Free

Cuffed players can attempt to break their cuffs by pressing keys:

| Action | Effect |
|---|---|
| **RMB (Use key)** | Attempts to damage HANDS cuffs |
| **Space (Jump key)** | Attempts to damage LEGS cuffs |

- Each press deals exactly **1 point** of durability damage
- After each press, a **random cooldown** of 0–40 ticks is applied before the next press registers
- Cuffs have **250 durability** — breaking free requires 250 successful presses
- When durability reaches zero, the cuffs **break and are destroyed** (no item drop)

---

## 🐕 Lead System

A player holding a **vanilla lead** can right-click a cuffed player to attach a leash:

- The leashed player is **teleported** to the leader if they get more than **3 blocks** away (checked every 10 ticks)
- Right-clicking the leashed player again **removes the leash**
- Only the player who attached the leash can remove it

**On disconnect:**
- If the **leader** disconnects — the leashed player receives an action bar message and the leash is detached. The leashed player's locked position is updated to their current location so they don't teleport on rejoin
- If the **leashed player** disconnects — the leader receives an action bar message and the leash is detached. The locked position is saved at the disconnect location

---

## 📺 Action Bar Status

Cuffed players see a persistent **action bar message** every second:

```
§cВы в наручниках [руки / ноги / руки и ноги]
```

This message is suppressed while a cuff application or removal progress bar is active.

The HUD also shows **durability bars** in the bottom-left corner:
```
Руки: 247/250   (green → orange → red as durability drops)
Ноги: 250/250
```

---

## 🛡️ Bypass

Players with the `cuffsx.bypass` permission **cannot be cuffed**. Any attempt is blocked immediately — the handcuff item is **not consumed**.

---

## 📊 Log System

All cuff events (APPLY and REMOVE) are recorded and stored persistently in world data (`cuffsx_log.dat`).

- Each entry expires **24 hours after it was recorded** (individually, not all at once)
- On expiry:
  - **REMOVE** entries are deleted silently
  - **APPLY** entries are moved to the applies archive (`cuffsx_applies.dat`) and a notification is sent to all players with `cuffsx.applies`

### 📂 Applies Archive

- Archived entries expire **6 hours after being archived**
- Viewable with `/cuffsx applies info`
- Manually clearable per-target with `/cuffsx applies clear <player>`
- The server checks for expired entries **once per minute**

---

## 🔌 Offline Cuff Removal

`/cuffsx remove <player>` works even if the player is **offline**:

- Cuff records are removed from world data immediately
- The speed modifier (from LEGS cuffs) is removed the next time the player joins the server
- The handcuff item is returned to the command executor
