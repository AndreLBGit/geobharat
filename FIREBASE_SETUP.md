# Switch on the online leaderboard (free, about 10 minutes)

The Leaderboard screen (This week / All-time / Ranked) works on every phone, but the list of other players only fills up once you connect a free Firebase database. Until then each player sees only their own points.

1. Go to https://console.firebase.google.com and sign in with a Google account. Click **Add project**, name it (for example `geobharat`), and turn Google Analytics off.
2. **Build > Authentication > Get started > Sign-in method > Anonymous > Enable > Save.**
3. **Build > Realtime Database > Create database.** Pick the region closest to your players and choose **Start in locked mode**.
4. Open the **Rules** tab of that database, replace everything with the rules below, and click **Publish**.
5. **Project settings** (gear icon) > **General** > **Your apps** > click the web icon `</>` > register the app (no hosting) > copy the `firebaseConfig` block.
6. On GitHub open `www/firebase-config.js`, click the pencil, replace `null` with the config like the example in that file, and commit.
7. Wait for the GitHub Pages and Android builds to finish. Install the new APK.

## Rules

```json
{
  "rules": {
    "queue": { "$lv": { ".read": "auth != null", ".write": "auth != null" } },
    "matches": { "$m": { ".read": "auth != null", ".write": "auth != null" } },
    "ratings": {
      ".read": "auth != null",
      ".indexOn": ["r"],
      "$uid": { ".write": "auth != null && auth.uid === $uid" }
    },
    "weekly": {
      "$week": {
        ".read": "auth != null",
        ".indexOn": ["p"],
        "$uid": {
          ".write": "auth != null && auth.uid === $uid",
          ".validate": "newData.hasChildren(['n','p','g']) && newData.child('n').isString() && newData.child('n').val().length <= 14 && newData.child('p').isNumber() && newData.child('p').val() <= 100000"
        }
      }
    },
    "alltime": {
      ".read": "auth != null",
      ".indexOn": ["p"],
      "$uid": {
        ".write": "auth != null && auth.uid === $uid",
        ".validate": "newData.hasChildren(['n','p','g']) && newData.child('n').isString() && newData.child('n').val().length <= 14 && newData.child('p').isNumber() && newData.child('p').val() <= 10000000"
      }
    }
  }
}
```

## Good to know

- Points are counted on each phone and sent to the board, so a determined player could fake a score. The rules cap the size of a score but cannot prove it was earned. Fine for a friendly board; for prizes you would need a server check.
- Player names are free text (14 letters). If someone picks a bad name, delete that entry in the Firebase console under `weekly`, `alltime` or `ratings`.
- The weekly board resets every Monday (a new `weekly/<date>` folder). Old weeks can be deleted any time.
