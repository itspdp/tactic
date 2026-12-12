# Tic Tac Toe Online

A mobile-friendly, Material 3 Expressive tic-tac-toe app with **four game modes**, **online multiplayer**, and a **computer opponent**. It runs entirely in the browser and is hosted for free on GitHub Pages, with Firebase handling the realtime part.

**Play it:** https://itspdp.github.io/tactic/

---

## Features

- **4 game modes:** Classic, Ultimate, Order & Chaos and Misère
- **Online play:**
  - Random matchmaking (players are paired only with others who picked the same mode)
  - Private rooms with a 4-letter room code (A to Z)
  - A live "players online" counter
- **Play the computer:** Easy, Medium or Hard in every mode
- **20-second move timer** with a 5-second warning. If time runs out, the game plays your weakest move for you
- **Leave-proof matches:** if a player leaves or goes offline, a medium-level computer takes their place and the opponent is notified immediately
- **Personalise:** temporary player name and mark colour (visible to your opponent), Auto / Light / Dark theme, six accent colours
- **Sound effects** generated in the browser (no audio files), with an on/off switch
- **Animations:** spring-physics motion, drawn marks, animated winning line, confetti
- **Mobile Back button support** (closes sheets, steps back, confirms before leaving a live match)
- **How-to guide in English and Hindi** inside the app
- **"Made by" pill** with an optional floating card you control from a small config file

---

## Game modes

| Mode | Board | How it works |
|---|---|---|
| **Classic** | 3×3 | Get three in a row (across, down or diagonal) to win. |
| **Ultimate** | 3×3 grid of 3×3 boards | Win small boards to claim them. The cell you pick inside a small board decides which small board your opponent must play in next. If you are sent to a finished board, you may play anywhere. Claim three small boards in a row to win. |
| **Order & Chaos** | 6×6 | Both players can place an X or an O on every turn. **Order** wins by making five of the same symbol in a row. **Chaos** wins by filling the board so that never happens. Order moves first and roles swap every round. |
| **Misère** | 3×3 | Same as Classic, but making three in a row makes you **lose**. A full board with no line is a draw. |

### Computer difficulty

| Level | Classic / Misère | Ultimate | Order & Chaos |
|---|---|---|---|
| Easy | Random moves | Random moves | Random moves |
| Medium | Wins and blocks (Misère: avoids completing a line) | Best-looking move with some randomness | Heuristic scoring with some randomness |
| Hard | Perfect play (never loses) | Looks one reply ahead | Heuristic scoring, and as Chaos it avoids giving Order an immediate five |

---

## Project structure

```
.
├── index.html          # the whole app (HTML, CSS, JS)
├── firebase-config.js  # your Firebase web config (you edit this)
├── credit-config.js    # "Made by" pill and floating card (you edit this)
└── README.md
```

There is no build step and no dependencies to install. Firebase is loaded from Google's CDN and the font from Google Fonts.

---

## Setup

### 1. Create the Firebase project

1. Go to the [Firebase console](https://console.firebase.google.com) and create a project (analytics can stay off).
2. **Build → Authentication → Get started → Sign-in method** and enable **Anonymous**.
3. **Build → Realtime Database → Create database.** Pick a region and start in locked mode.
4. On the database's **Rules** tab, paste this and click **Publish**:

   ```json
   {
     "rules": {
       ".read": "auth != null",
       ".write": "auth != null"
     }
   }
   ```

5. **Project settings (gear) → Your apps → Web (`</>`)**: register an app and copy the `firebaseConfig`. The `databaseURL` is also shown on the Realtime Database page.

### 2. Add your config

Open `firebase-config.js` and replace the placeholder values. Paste **only the `{ ... }` object**. Do not paste `<script>` tags, `import` lines or `initializeApp()`:

```js
export default {
  apiKey: "...",
  authDomain: "your-project.firebaseapp.com",
  databaseURL: "https://your-project-default-rtdb.firebaseio.com",
  projectId: "your-project",
  appId: "..."
};
```

### 3. Deploy to GitHub Pages

1. Push the files to a GitHub repository.
2. **Settings → Pages → Build and deployment:** deploy from branch `main`, folder `/ (root)`.
3. Open `https://<username>.github.io/<repo>/` after a minute or two.

Computer mode works even before Firebase is configured. Online features need steps 1 and 2.

### Run locally

The app uses ES modules, so it must be served over HTTP (opening the file directly will not work):

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## Customising

### "Made by" pill and floating card

Edit `credit-config.js`:

```js
export default {
  cardEnabled: false,          // false = pill visible, card disabled; true = tapping opens the card
  pill: "Made by Pranay",
  line1: "Hi, I'm Pranay. I built this game!",
  line2: "Tap a button below to say hello.",
  buttons: [
    { label: "My website", url: "https://example.com" },
    { label: "Email me", url: "mailto:you@example.com" }
  ]
};
```

Set `cardEnabled: true` once your details are in. Button links may start with `https://`, `http://`, `mailto:` or `tel:`.

### Theme and accent colours

Players choose these in the app (tap their name on the home screen). To change the available accents or mark colours, edit the `ACC` and `MARKS` arrays near the top of the script in `index.html`.

---

## How online play works

Everything is stored in Firebase Realtime Database:

| Path | Purpose |
|---|---|
| `games/<CODE>` | One room: mode, board, turn, round, player names and colours, who has left |
| `lobbies/<mode>` | One waiting player per mode, used for random matchmaking |
| `presence/<id>` | One entry per open page, removed automatically on disconnect (powers the online counter) |

- Moves, joins and rematches are written with **transactions**, so two clients cannot claim the same room or move twice.
- Each client counts its own 20-second timer. If the mover's page is frozen, the opponent's client plays the weakest move after a 6-second grace period.
- When a player leaves or disconnects, their `left` flag is set and the remaining client marks the room as bot-controlled and plays medium-level moves for the missing side. The room is deleted once both players have left.

---

## Security notes

- A Firebase **web API key is not a secret**. It identifies your project and is meant to be public. GitHub may still flag it as a "Google API key": you can dismiss that alert as a false positive.
- Optional hardening: in Google Cloud Console go to **APIs & Services → Credentials**, open the browser key, and under **Application restrictions** choose **HTTP referrers** with `https://<username>.github.io/*`.
- The database rules above only require anonymous sign-in, and moves are validated by the client inside transactions. A determined player with a modified client could cheat. That is fine for a casual game, but this is not tournament-grade anti-cheat.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Firebase is not configured yet" | `firebase-config.js` still has placeholder values, or the browser or GitHub Pages is serving an old cached copy. Re-upload the file and hard-refresh (Ctrl+Shift+R). Check `https://<username>.github.io/<repo>/firebase-config.js` shows your real key. |
| Everything below the app shows as plain text | A `</script>` tag was pasted into the config. Keep only the `{ ... }` object in `firebase-config.js`. |
| "Count unavailable" next to the online counter | The database rules are not the root-level rules shown above. |
| "Can't connect" | Check that Anonymous sign-in is enabled and the config values are correct. Open the browser console for details. |
| Room code letters look wrong (e.g. "AND") | Your browser's auto-translate is rewriting single letters. The code tiles are marked "do not translate", but you can also turn translation off for the site. |
| The old version still shows after an update | Hard-refresh, or clear the site data on mobile. |

---

## Known limitations

- The **online counter** counts open pages, not unique people.
- A player who is replaced by the computer cannot rejoin that match.
- **Hard** in Ultimate and Order & Chaos is strong but not unbeatable.
- If both players lose connection abruptly, the room may stay in the database. You can delete old entries under `games` from the Firebase console. The old `lobby` node from earlier versions is no longer used and can be deleted too.
- Needs a modern browser (ES modules, CSS `color-mix`, Web Audio).

---

## Tech stack

- Plain HTML, CSS and JavaScript (no framework, no build step)
- Firebase Authentication (anonymous) and Realtime Database
- Web Audio API for sounds
- Roboto Flex and Noto Sans Devanagari from Google Fonts
- Hosted on GitHub Pages

---

## License

Add a `LICENSE` file of your choice (MIT is a common pick for hobby projects).

---

Made by **Pranay**
