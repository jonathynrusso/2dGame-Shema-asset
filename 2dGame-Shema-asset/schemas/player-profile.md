# Player profile (planned)

Stored per signed-in user, keyed by the Firebase Auth user ID (`uid`).

| Field | Type | Notes |
|---|---|---|
| `uid` | string | Firebase Auth user ID (document ID) |
| `email` | string | From the sign-in provider |
| `provider` | string | `password` or `google.com` |
| `createdAt` | timestamp | First sign-in |
| `bestWave` | number | Highest wave reached |
| `gamesPlayed` | number | Total games started |
| `victories` | number | Games won |

Not implemented yet: the game currently uses Firebase Authentication only and does not store progress in the cloud.
