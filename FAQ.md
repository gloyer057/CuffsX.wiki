# ❓ FAQ

---

### 🐢 A player still can't move after their cuffs were removed offline. Why?

The speed modifier applied by LEGS cuffs is stored in the player's entity attributes. When cuffs are removed via command while the player is offline, the modifier cannot be removed in real time. It will be **automatically cleared the next time the player joins** the server.

---

### 💪 Can a player break free from handcuffs?

Yes. Pressing **RMB** damages HANDS cuffs, pressing **Space** damages LEGS cuffs. Each press deals **1 durability damage**. Cuffs have **250 durability**, so breaking free requires 250 presses. A random cooldown of 0–40 ticks applies between each press. When durability hits zero, the cuffs break and are destroyed.

---

### 🔗 Can I cuff a player who is already cuffed?

Yes. If a player already has one type of cuffs (e.g. HANDS), you can apply the other type (LEGS) **instantly** without a progress bar.

---

### 📡 What happens if the cuffed player disconnects while on a leash?

The leash is automatically detached. The leader receives an action bar message. The cuffed player's locked position is updated to where they were when they disconnected — so they won't be teleported back to the original cuffing location when they rejoin.

---

### 🚶 What happens if the leader disconnects?

The leash is detached. The leashed player receives an action bar message. Their locked position is saved at their current location.

---

### 🔧 Can I remove cuffs from a player who is not online?

Yes, use `/cuffsx remove <player>`. The cuff records are removed from world data immediately. The speed restriction will be lifted when the player next logs in.

---

### 🚫 Why can't I cuff a specific player?

Two possible reasons:

1. The player has the `cuffsx.bypass` permission — they are immune to handcuffs
2. The player is inside an **FTB Chunks** claim that doesn't belong to your team — cuffing inside foreign claims is blocked

---

### 💾 Does the log survive server restarts?

Yes. All log entries are stored in `cuffsx_log.dat` inside the world's `data/` folder and persist across restarts. Entries expire individually 24 hours after they were recorded.

---

### 📂 What is the applies archive?

When an APPLY log entry expires (24 hours after the cuffing event), instead of being deleted it is moved to a separate archive (`cuffsx_applies.dat`). This lets admins review past cuffing events even after they leave the main log. Archive entries expire **6 hours after being archived**.

Players with `cuffsx.applies` receive a chat notification when an entry is archived.

---

### ⚡ The handcuff system is being abused. Can I disable it temporarily?

Yes. Use `/cuffsx disable` to prevent any new cuffs from being applied. Use `/cuffsx enable` to re-enable it. Requires `cuffsx.disable` / `cuffsx.enable` permissions.

---

### 📦 Is LuckPerms required?

Yes. LuckPerms is required for all permission checks. Without it the mod will not function correctly.

---

### 🗺️ Is FTB Chunks required?

No. FTB Chunks is **optional**. If it is not installed, the claim check is skipped and cuffing works everywhere. The mod detects FTB Chunks automatically at runtime.

---

### 🎨 The cuff textures look wrong / don't appear. Why?

The cuff textures are **generated at runtime** by the client using `NativeImage`. They appear as metal bands on the wrists (HANDS) and ankles (LEGS) of the cuffed player. If they don't appear, make sure you are running the mod on the **client side** as well — the mod must be installed on both server and client.

---

### 👁️ Can other players see the cuffs on someone?

Yes. The cuff overlay is rendered for **all players** who can see the cuffed player. The visual is synced via a network packet sent to all nearby players when cuffs are applied or removed.
