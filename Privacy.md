# Privacy

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/UNKNOWN-X0/The-Long-Table/images/card-crew.png" width="220" alt="Your card shows only while you hold it"><br><sub>Your card shows only while you hold it</sub></td></tr></table>

- **No account, no analytics, no tracking.** Nothing is collected.
- **On one phone, everything stays on that phone:** the table and emblems, settings, your packs and roles, scores, display, sound and language, and a saved round. It lives in the browser's local storage; a private window forgets it.
- **Community packs and roles ship with the site**, so nothing is fetched from GitHub while you play.
- **In a room**, the server keeps each room in memory and sends every phone a scrubbed copy of the game plus its own card. The word never reaches an imposter's phone, and nobody learns who holds which role until the game ends. Besides the game, it shares only each player's emblem and whether their phone is connected.
- To survive a restart, the server saves rooms, including the word in play, to a file readable only by its owner and never committed. Self-hosters can turn it off with `ROOM_STORE=off`.
- **Error reports** name the version, mode, phase, player count and recent actions by name; never the word, the near miss, or who was dealt what.
