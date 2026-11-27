# Lootline

**Chest routes, a chest counter and your match history for Fortnite. Free, for Windows.**

Lootline is for players who hunt chests. It started as a Pirate Token tool (about 1 token per
137,500 chests, so chests per match is everything). It draws a chest route on Fortnite's own minimap
and big map, counts every chest you open, and keeps a history of every game you've played.

It **never reads or changes game memory and never sends input to the game.** It only looks at your
screen, like a person would, and reads Fortnite's own replay files after a match.

- [Download and setup](#download)
- [Using Lootline](#using-lootline)
- [How chest counting works](#how-chest-counting-works)
- [Supporters](#supporters)
- [Troubleshooting](#troubleshooting)

---

## Download

Grab **`Lootline-Setup-x.y.z.exe`** from the [Releases](https://github.com/Lootlinefn/lootline-releases/releases/latest) page and run it (no
admin needed). Or take the portable zip, unzip it anywhere and run `Lootline.exe`.

Windows may show "Windows protected your PC" because the app isn't code-signed. Click
**More info → Run anyway**.

### Fortnite settings it needs
- **Window Mode: Windowed Fullscreen**. Exclusive Fullscreen hides every overlay.
- **Record Replays: On**. The chest counter and your match history come from replays.

The **Home** tab warns you if either one looks wrong.

### First time in a match
Nothing to set up. Open a chest and Lootline reads the word `CHEST` in its XP popup, learns what it
looks like on your screen, and starts counting live. The first time you press **M**, it does the same
for the big map. (If live counting ever stops working, press **F10** while a chest's popup is on screen
and drag a box around the word `CHEST` to set it up by hand.)

---

## Using Lootline

Open **Lootline**. One window does everything, whether Fortnite is open or not:

| Tab | What it's for |
|---|---|
| **Home** | Overlay on/off switch, whether Fortnite is running, the route you'll follow, quick stats and token odds |
| **History** | Every game: chests, seconds per chest, placement, where you landed and your path on the map. Also a heatmap of everywhere you've been and your best drop spots |
| **Build** | Make your own route: click chests in order, drag a box to add many, auto-route, best order |
| **My Routes** | Your routes and the starter routes. **Use in game** switches the overlay to that route |
| **Community** | Browse, download, like and share routes with other players |
| **Settings** | Hotkeys, distances, sounds, what's drawn, planning, streaming |

In Fortnite's lobby, a **LOOTLINE** tab appears after the menu (PLAY, LOCKER, SHOP... and your V-Bucks).
Click it for a menu that opens the app straight to Home, History, My routes, Build, Community or Settings.
It's Lootline's own window drawn on top; Fortnite itself isn't changed.

Other Lootline users get a **USES LOOTLINE** tag above their name in the lobby and next to their name in
your squad list during a match (fills too), and supporters get a gold **LOOTLINE SUPPORTER** tag.

**The in-game overlay only ever appears while Fortnite is open.** Lootline starts it when Fortnite
starts (if the switch on Home is on) and closes it when Fortnite closes. It also hides whenever you
tab out of Fortnite. Closing the Lootline window while you're in a match asks whether to keep the
overlay running in the background.

### In game
- A dotted route on the minimap, the next chest's pin on the compass, and a chest arrow around the crosshair
- A quest-style card under the minimap: route progress, next chest, storm number and time to the
  next storm, and storm damage taken toward storm sickness
- Press **M** for the full route, every map layer and a side panel on Fortnite's big map

| Key | Action |
|---|---|
| M | Big map with route and panel |
| Page Down / Page Up | Skip next chest / undo |
| Delete | New round |
| Shift+Delete | Plan a route from where you are |
| Insert | Hide / show everything |
| End, Shift+End | Re-do big map / minimap setup |
| F10 | Box the word `CHEST` by hand (only if automatic setup didn't work) |

Every key can be changed in **Settings**.

### Storm timer
Lootline reads `STORM n OF 12` from the HUD and starts from a default storm schedule. It learns the
real timings from your own games, so the "next storm" countdown gets more exact the more you play.
A `~` in front means it's an estimate until the HUD has been read in that game.

### Share your games
On **History**, pick a game (or none, for all your games) and press **Share card**. You get an image with
your chests, time per chest, placement, path on the map and token odds, sized for TikTok, Reels, Shorts and
Reddit. It's copied to the clipboard and saved to `Pictures\Lootline`.

Lootline can also show what you're doing on your **Discord** profile ("Hunting chests · 14 chests this
match"). Turn it off in Settings.

### Sharing routes
Routes are small `.lootline` files. Double-click one to open it in Lootline, send it to a friend, or
share it on the **Community** tab.

---

## How chest counting works

There are two counts: a **live** one during the match and an **exact** one from the replay after it.

**Live, during the match.** Lootline watches the strip where chest XP popups appear and counts each
new `CHEST` line, including `RARE CHEST`, `SPRITE CHEST` and `CHEST X2`, `X3`… Chests you break open
give no XP, so the live count can't see them. The replay adds them.

**Exact, after the match.** Fortnite saves every match as a `.replay` file in
`%LOCALAPPDATA%\FortniteGame\Saved\Demos`. When one finishes, Lootline reads it (about 2 seconds,
at low priority) and the replay's numbers replace the live ones:

- A chest counts when the replay records **you** as the one who searched it, so teammates' chests never
  count as yours.
- A chest you broke counts if loot actually came out of it.
- A chest with no recorded opener counts only if you were the only player near where its loot came out.
- Normal, rare, faction, relic, sprite, loot-cannon, extraction and buried chests count. Ammo boxes,
  food boxes and fishing barrels don't.

Your totals are kept even after Fortnite deletes old replay files. Over about 100 test games the
replay count matched other chest-counting sites to within a few percent.

### Known limits
- Broken chests are the least certain part and can be a few percent off over many games.
- Your replay only contains what happened near you, so the team tally is "chests your team got near you".
- A match that never finished properly (a crash, for example) has an unreadable replay.
- Fortnite updates can add new chest types; counts can drop until Lootline is updated.
- Tested in Zero Build Solo, Duos and Squads.

### What it won't do
- No reading or changing Fortnite's memory, no injecting into the game, no hooking its graphics.
- Screen reading uses normal desktop screenshots, like OBS or Discord. The overlay is an ordinary window.
- Replays are read from your own drive **after** a match, the same files chest-counting websites read.
- It doesn't show other players' positions or anything Fortnite doesn't already show you.

No third-party tool can promise Epic won't object; Epic Player Support is the authority on what's
allowed. Using any overlay is at your own risk.

---

## Supporters

[![Support Lootline on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/lootline)

Lootline is free, and every feature is free. If you'd like to support it, tip on
[**Ko-fi**](https://ko-fi.com/lootline) (or the **SUPPORT** tab at the top of the app). Tip **$2 or more** and write `FN: YourFortniteName` in the message.
Your name then shows up **glowing gold with sparkles** whenever it appears in the killfeed of anyone
running Lootline, with an extra gold burst when you're the one eliminated. Fortnite itself isn't
changed, so only Lootline users see it. It can take a few minutes to show up.

Everyone else who uses Lootline gets a **blue highlight** in other Lootline users' killfeeds, so you
can spot each other. To do that, Lootline reads your Fortnite name from above your health bar and sends
**only that name** to the Lootline server about once a day. Turn it off in **Settings → Show me to
other Lootline users**.

Forgot to add your name, or made a typo? Message on Ko-fi and it'll be fixed by hand.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Overlay never appears | Check the switch on **Home** is on, Fortnite is in **Windowed Fullscreen**, and Fortnite is the active window |
| Route is in the wrong place on the minimap | Press **Shift+End** in a match to redo the minimap setup |
| Big map route is off | Press **End** with the big map open to redo it |
| Chests don't count live | Open another chest so it can set itself up, or press **F10** and box the word `CHEST` while its popup is on screen |
| No games in History | Turn on **Record Replays** in Fortnite and finish a match |
| Storm countdown looks wrong | It corrects itself once the HUD shows `STORM n OF 12`, and improves after a few games |
| Windows blocks the installer | **More info → Run anyway** (the app isn't code-signed) |
| Something else | **Settings → Copy support info**, then paste it into your bug report |

Your settings, calibration, stats, routes and history are stored in `%LOCALAPPDATA%\Lootline`, so
updating or reinstalling keeps them. Nothing is uploaded except routes you choose to share and, unless
you turn it off, your Fortnite name (for the killfeed highlight).

---

## Credits
- Chest and map locations: [fortnite.gg](https://fortnite.gg)
- Text reading: Windows OCR
- Replays: [FortniteReplayReader](https://github.com/Shiqan/FortniteReplayDecompressor)
- OpenCV, NumPy, Pillow, mss, psutil (licenses in `release/licenses/`)

Lootline is a fan-made tool, not affiliated with, endorsed by or sponsored by Epic Games. Fortnite is
a trademark of Epic Games, Inc.

Free to download and use. The code is not open source — see the app's license (shown on first run and in the download).
