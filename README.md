# Guardians of the Chronoshard Catacombs: Multiplayer

A browser board game (V6: XP, stat points, class skill trees, role-based enemies, organic rooms) with 3D heroes, a leaderboard and online co-op where the host runs a save file and picks
who commands each hero. It is a plain static website: no build step, no server of your own, and nothing depends on
Claude. Put the folder on GitHub Pages (steps below) and share the link.

## What is in the folder

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `img/` | Hero pictures (24 files) |
| `vendor/three.min.js` | 3D engine (three.js r128), included so the game never loads it from a CDN |
| `vendor/peerjs.min.js` | Peer-to-peer connections for multiplayer |
| `config.js` | Optional settings: leaderboard server and multiplayer options |
| `supabase.sql` | One-time setup for the leaderboard |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The passphrase on the first screen is set in `index.html`: search for `const PW =`. It is only a speed bump, since
anyone can read it in the page source.

---

## Put it on GitHub Pages

1. **Make a GitHub account** at github.com if you do not have one.
2. **Create a repository.** Click the **+** at the top right, then **New repository**. Name it, for example,
   `chronoshard-catacombs`. Choose **Public** (free Pages needs a public repository on a free account). Leave the
   README and .gitignore options unticked. Click **Create repository**.
3. **Upload the files.** On the new empty repository page click **uploading an existing file**.
   Unzip this package on your computer, then drag **everything inside the folder** into the browser window: `index.html`,
   `config.js`, `supabase.sql`, `README.md`, `.nojekyll`, and the `img` and `vendor` folders.
   Dragging folders keeps their structure. If `.nojekyll` is hidden on your computer, skip it; the game still works.
   Write a message like "Add game", then click **Commit changes**.
   (The `img` folder has 24 files and `vendor` has 2, well under GitHub's limits.)
4. **Turn on Pages.** In the repository click **Settings**, then **Pages** in the left menu. Under **Build and
   deployment**, set **Source** to **Deploy from a branch**. Set **Branch** to `main` and the folder to `/ (root)`,
   then click **Save**.
5. **Wait about a minute, then open your link:** `https://YOUR-USERNAME.github.io/chronoshard-catacombs/`
   (the Pages settings page shows the exact address). Send that link to your players.

To update the game later, open the file on GitHub, click the pencil icon (or **Add file, Upload files**), and commit.
The site refreshes in a minute or two.

---

## Co-op multiplayer

Co-op uses your normal save files. The same save can be played solo or co-op, and co-op progress is saved to it.

1. **Host:** make a save file the usual way (Save files → New world, give it a name). Open the world and press
   **🌐 Host co-op with this save**. A 5-letter room code and a link appear.
   (A world whose campaign is complete shows a co-op button for each difficulty.)
2. **Friends:** open the game, go to **Save files** and press **🌐 Join a co-op game** (also on the main menu).
   Enter your name and the room code, then **Join**. Friends do not need a save of their own.
3. **Host:** under **Who plays whom**, choose which player commands each hero, then press **Start co-op**.
   Heroes are split evenly by default. The host cannot play heroes given to someone else.
4. In play, the bar under the hint shows who controls the active hero. Each player:
   - takes their own hero's turns, spends that hero's stat points and skill points (🌳 Skills button, or the Stats & skills button on a hero card) and uses their potions,
   - can open and look at any other hero's skill tree, but only the hero's own player can spend its points,
   - buys, sells and equips gear for their own heroes (the shop opens only on the screen of whoever pressed it),
   - cannot act for another player's hero. Buttons for another player's hero (equip, potions, buy, sell) and host-only buttons are greyed out, and hovering one says why.
   Moving on (start room, next room, descend to the next dungeon, return after a wipe, party changes) is the host's. Everyone can spend their own heroes' points in the quiet moments between rooms, after a boss and after a wipe. If a player leaves, their heroes go
   to the host.
5. To go back to solo, quit to the save files and press **Continue** on the same world.

How it works: every browser runs the same game from the same random seed. Each command goes to the host, who checks
the sender controls that hero, numbers it and relays it to everyone, so all screens stay identical. Connections are
direct between browsers; the free public PeerJS cloud only introduces players to each other.

Good to know:
- The game checks `version.json` when it opens and when you host or join. If the copy in your browser is out of date it reloads itself with the new one, so nobody needs to hard-refresh. Each update gets a new build number (shown in the co-op bar); a player on a different build is refused with a message.
- The host's browser tab is the room. If the host closes it, the game ends for everyone.
- Only the host's save file changes during co-op; friends keep nothing locally. Co-op progress counts on the host's leaderboard entry.
- Most home networks work. Strict school or company networks can block direct connections; if players cannot join,
  add a TURN server under `iceServers` in `config.js` (a free account at metered.ca or similar works).
- If a player's screen ever drifts out of step the bar shows "Out of sync". Leave and rejoin.
- To run your own signalling server instead of the public one, see the `peerHost` settings in `config.js`
  (open-source `peerjs-server`).

---

## Leaderboard (optional, free)

The leaderboard ranks every named save file by enemies killed, damage done and crystals (Chronoshards) recovered.
Scores post after each boss. It needs a small online database; the free Supabase plan is plenty.

1. Go to supabase.com, sign up and click **New project**. Pick any name and password and wait for it to finish.
2. Open **SQL Editor**, click **New query**, paste the contents of `supabase.sql` and click **Run**.
3. Open **Project Settings, API**. Copy the **Project URL** and the **anon public** key.
   (Never use the `service_role` key.)
4. In your GitHub repository open `config.js`, click the pencil icon, paste the two values between the quotes for
   `supabaseUrl` and `supabaseKey`, and commit.
5. Reload the game. **Leaderboard** on the main menu now shows scores. New worlds ask for a save name and a player
   name; both appear on the board.

Anyone with the link can post scores, so treat the board as friendly rather than cheat-proof. To clear it, open
**Table Editor, scores** in Supabase and delete rows.

---

## Running it on your own computer

Browsers block some features when a page is opened as a file, so serve the folder instead. With Python installed,
open a terminal in the folder and run `python3 -m http.server 8000`, then visit http://localhost:8000.

