# Contributing and Development

Bug reports, ideas and pull requests are welcome; start with an [issue](https://github.com/UNKNOWN-X0/The-Long-Table/issues/new/choose). The [README](https://github.com/UNKNOWN-X0/The-Long-Table#readme) has the full architecture and a recipe for every common change; this page is the short version.

## The stack
React 19 and Vite in the browser; a zero-dependency Node server for rooms, with live updates over Server-Sent Events. The rules engine is plain JavaScript that both share.

```
src/core/       the rules: reducer, roles, scoring (no React)
src/content/    words, community packs and roles, release notes
src/features/   screens shared by both ways to play
src/modes/      one phone (local) and rooms (online)
src/ui/         icons, primitives, themes, styles, sound
src/i18n/       English, Thai and German
server/         static files plus the room API
tools/          verify, coverage, fingerprint, icons, community
```

## Checks

```sh
npm test          # rules, server, words, strings, icons, styles: seconds, no browser
npm run coverage  # the same, against a floor per module
npm run verify    # everything, including the build and three browser sweeps
```

- **Browser sweeps:** `screens` draws every screen in three languages, `endings` plays every way to win, and `rooms` runs four phones through a room.
- **Fingerprint:** 400 scripted games plus every word and string, hashed into one committed line. A change that moves it is a rules or content change. Dump before and after (`node tools/fingerprint.mjs --dump <file>`), read the diff, then `npm run fingerprint -- --write`.

## Common changes
- **A role:** one card of data in `src/core/roles/`. It is never code; the blocks are listed in `roles/card.js`. Tests validate it and check it for balance.
- **A way to win:** one row in `src/core/scoring/index.js`.
- **Words:** `src/content/words/builtin/{en,th,de}.js`, ten packs of a hundred pairs each.
- **A language:** a strings table in `src/i18n/strings/` plus a word pack file.
- **A game:** one entry in `src/games/index.js` plus its screens.
- **A theme:** an entry in `src/ui/theme/themes.js` plus its palette in `tokens.css`. A test checks contrast.

**Before a pull request:** `npm run verify`, and a CHANGELOG line for anything a player will notice. Design rules live in [DESIGN.md](https://github.com/UNKNOWN-X0/The-Long-Table/blob/main/DESIGN.md); project rules in [STANDARDS.md](https://github.com/UNKNOWN-X0/The-Long-Table/blob/main/STANDARDS.md).

## Licence
Code under MIT. Built-in and community word packs and roles under CC BY-NC-SA 4.0. Icons from Lucide (ISC). See [NOTICE.md](https://github.com/UNKNOWN-X0/The-Long-Table/blob/main/NOTICE.md).
