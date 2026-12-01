# Player data

The game keeps three kinds of player data. Signed-in players are keyed by the Firebase Auth user ID (`uid`); guests are stored on the device only under the owner name `guest`.

## 1. Run checkpoint (local and cloud)
One saved run per map. Saved on the device for everyone, and also uploaded to Cloud Firestore for signed-in players so a run can continue on another device.

| Field | Type | Notes |
|---|---|---|
| `version` | number | Always 1 for now |
| `updatedAt` | date | When the checkpoint was written |
| `mapID` | string | Which map the run is on |
| `wave` | number | Current wave |
| `victory` | bool | The win screen was reached |
| `money` | number | Current cash |
| `health` | number | Base health |
| `unlockedTowers` | array | Tower ids available |
| `towers[]` | array | `type`, `x`, `y` (map coordinates), `levels` (3 path levels), `priority` |

The game rejects a checkpoint whose values are out of range (for example a negative wave or more than 256 towers).

## 2. Global upgrades (device only)
| Field | Type | Notes |
|---|---|---|
| `scrap` | number | 0 to 1,000,000 |
| `levels` | array of 4 | Rapid Fire, Long Range, Starting Cash, Wave Bonus (0 to 5 each) |

Stored in UserDefaults under `globalUpgrades.account-<uid>` or `globalUpgrades.guest`. Not uploaded to the cloud yet.

## 3. Account
Managed by Firebase Authentication: email, provider (`password` or `google.com`) and uid. No profile document is stored.
