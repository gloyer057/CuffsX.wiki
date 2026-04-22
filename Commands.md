# ⌨️ Commands

All commands use the `/cuffsx` prefix.

---

## 🟢 `/cuffsx enable`

**Permission:** `cuffsx.enable`

Enables the handcuff system globally. Players can be cuffed again after this command.

---

## 🔴 `/cuffsx disable`

**Permission:** `cuffsx.disable`

Disables the handcuff system globally. No new cuffs can be applied while disabled. Existing cuffs remain active.

---

## 📋 `/cuffsx list`

**Permission:** `cuffsx.list`

Shows all currently cuffed players with cuff type, who applied them, and how long ago.

**Example output:**
```
Steve | HANDS | applied by: Alex | 142 sec. ago
Steve | LEGS  | applied by: Alex | 142 sec. ago
```

---

## ✂️ `/cuffsx remove <player>`

**Permission:** `cuffsx.remove`

Forcibly removes **all handcuffs** from a player. Works on both **online and offline** players.

- **Online** — restrictions are removed immediately, HUD is updated
- **Offline** — cuff records are cleared from world data; the speed modifier is removed on their next login
- The handcuff item is returned to the command executor's inventory

**Examples:**
```
/cuffsx remove Steve
/cuffsx remove OfflinePlayer123
```

---

## 📜 `/cuffsx log`

**Permission:** `cuffsx.log`

Shows all cuff interactions (APPLY and REMOVE) from the last **24 hours**.

Each entry shows: action type, who applied, target, cuff type, coordinates, and timestamp.

**Example output:**
```
APPLY  | Alex → Steve | HANDS | (120.0, 64.0, -88.0) | 21.04.2026 14:32:05
REMOVE | Alex → Steve | HANDS | (120.0, 64.0, -88.0) | 21.04.2026 14:45:11
```

> Entries expire individually 24 hours after they were recorded.
> Expired APPLY entries are automatically moved to the applies archive.

---

## 📂 `/cuffsx applies info`

**Permission:** `cuffsx.applies`

Shows all entries in the **applies archive** — APPLY records that have aged out of the main log (older than 24 hours from the cuffing event).

Each entry shows: who applied → target, cuff type, and original date/time.

**Example output:**
```
=== Applies ===
Alex → Steve | HANDS | 20.04.2026 13:00:00
Alex → Steve | LEGS  | 20.04.2026 13:00:00
```

---

## 🗑️ `/cuffsx applies clear <player>`

**Permission:** `cuffsx.applies`

Removes all applies archive entries where `<player>` is the **target** (the one who was cuffed).

Entries are deleted immediately from the archive file. If not cleared manually, they expire automatically **6 hours after being archived**.

**Example:**
```
/cuffsx applies clear Steve
```
