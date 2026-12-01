# Hosting and Local Setup

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/UNKNOWN-X0/The-Long-Table/images/join-a-room.png" width="240" alt="On the website, rooms say they need the server"><br><sub>On the website, rooms say they need the server</sub></td></tr></table>

**One phone** needs nothing but a browser: [play online](https://unknown-x0.github.io/The-Long-Table/). **Rooms** (everyone on their own phone) need the game's small Node server, on your wifi or online.

## Run it on your computer

Install **Node.js 22 or newer**, then:

```sh
git clone https://github.com/UNKNOWN-X0/The-Long-Table.git
cd The-Long-Table
npm install
```

| You want | Command | Open |
|---|---|---|
| Try it on this computer | `npm run dev` | `http://localhost:5174` |
| A game night, everyone on their own phone | `npm run party` | the address it prints, on every phone |
| Work on the screens with rooms | `npm run serve` and, in a second terminal, `npm run dev` | `http://localhost:5174` |

To update later: `git pull` then run it again. New community packs and roles come with the update; nothing is fetched from GitHub while you play.

### Without a terminal
- **Mac:** double-click **The Long Table.app** (the table icon). The first time, right-click it and choose **Open**. It opens Terminal, installs what is missing, builds, starts the server and opens the browser.
- **Windows:** double-click **Play The Long Table.bat**. The first run leaves a **The Long Table** shortcut with the game's icon beside it, to use or pin to Start from then on.

### Game night checklist (`npm run party`)
- When macOS asks about incoming connections for **node**, choose **Allow**.
- Everyone joins the same wifi (a guest network often blocks phones from seeing each other) and types the address the terminal printed.
- The host taps **Play in a room**; the others join with the code.
- Anyone on that wifi can open the address. Press **Ctrl-C** to stop.

## Host it online
Pass-and-play is a static site: `npm run build`, then put `dist/` on any static host. The live copy is GitHub Pages, published on every push to `main`. Rooms cannot run there.

Rooms need a host that runs Node (Render, Railway, Fly, or your own machine). `render.yaml` sets up Render. Anywhere else: build with `npm install && npm run build`, start with `npm start`.

| Setting | What it does |
|---|---|
| `PORT` | The port to listen on (5173 by default). |
| `ROOM_CODE_LENGTH` | Room code length, 4 to 12. Four is right across a table; use six on a public address. |
| `ROOM_STORE` | Where rooms are saved so they survive a restart (`.rooms.json` by default). Point it at a persistent volume on hosts that wipe their disk, or set `off`. |
| `ROOM_RESTORE_MS` | How long a saved room can be resumed after a restart (one hour by default). |

The saved rooms file holds the word in play: it is written readable by its owner only and is never committed. Rooms idle for six hours are cleared.
