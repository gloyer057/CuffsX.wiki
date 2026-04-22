
CuffsX uses [LuckPerms](https://luckperms.net/) for all permission checks. All permissions default to **`false`** unless explicitly granted.

---

## 📋 Permission Table

| Permission | Description | Default |
|---|---|---|
| `cuffsx.enable` | Allow use of `/cuffsx enable` | `false` |
| `cuffsx.disable` | Allow use of `/cuffsx disable` | `false` |
| `cuffsx.list` | Allow use of `/cuffsx list` | `false` |
| `cuffsx.remove` | Allow use of `/cuffsx remove <player>` (online & offline) | `false` |
| `cuffsx.log` | Allow use of `/cuffsx log` | `false` |
| `cuffsx.applies` | Allow use of `/cuffsx applies info` and `/cuffsx applies clear` | `false` |
| `cuffsx.bypass` | Player **cannot be cuffed** by anyone | `false` |

---

## 🛡️ `cuffsx.bypass`

Players with this permission are **immune to handcuffs**. Any attempt to apply cuffs to them is blocked immediately — the item is **not consumed** and the applier receives a message in both the action bar and chat:

> *У данного человека bypass к наручникам, вы не можете на него их надеть.*

This permission is `false` by default and must be explicitly granted:

```
/lp user <player> permission set cuffsx.bypass true
```

To remove bypass:

```
/lp user <player> permission unset cuffsx.bypass
```

---

## 📁 `cuffsx.applies`

Grants access to the **applies archive** system:
- View archived apply records via `/cuffsx applies info`
- Delete records for a specific target via `/cuffsx applies clear <player>`

Players with this permission also receive a **chat notification** when an APPLY log entry expires (24 hours after the cuffing event) and gets moved to the archive.

---

## ⚙️ Recommended LuckPerms Setup

**Admin group** — full access:
```
/lp group admin permission set cuffsx.enable true
/lp group admin permission set cuffsx.disable true
/lp group admin permission set cuffsx.list true
/lp group admin permission set cuffsx.remove true
/lp group admin permission set cuffsx.log true
/lp group admin permission set cuffsx.applies true
```

**Moderator group** — monitoring only:
```
/lp group moderator permission set cuffsx.list true
/lp group moderator permission set cuffsx.log true
/lp group moderator permission set cuffsx.applies true
```

**VIP / protected player** — bypass:
```
/lp user <player> permission set cuffsx.bypass true
```
