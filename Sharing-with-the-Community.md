# Sharing with the Community

Word packs and roles players write can join every table's library, under **From the community**.

## Share yours

<table><tr><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/UNKNOWN-X0/The-Long-Table/images/share-pack.png" width="240" alt="Send this to anybody, or Share it with everyone"><br><sub>Send this to anybody, or Share it with everyone</sub></td><td align="center" valign="top"><img src="https://raw.githubusercontent.com/wiki/UNKNOWN-X0/The-Long-Table/images/community-packs.png" width="240" alt="Where shared packs appear"><br><sub>Where shared packs appear</sub></td></tr></table>
1. In the game, open your pack or role.
2. Tap **Share it with everyone**. A short GitHub form opens with your code filled in: [Share a pack](https://github.com/UNKNOWN-X0/The-Long-Table/issues/new?template=share-a-pack.yml) · [Share a role](https://github.com/UNKNOWN-X0/The-Long-Table/issues/new?template=share-a-role.yml).
3. Add a name to credit if you like, tick the two boxes, and submit.

Somebody reads every word and every role before it goes in, and every role is checked for balance (see [[Roles|Imposter Roles]]). Once merged, it ships with the next update of the site.

**Rules of the shelf:** words you wrote or may share (they are shared under CC BY-NC-SA 4.0); nothing that names a real private person; nothing cruel. A pack for adult tables is marked **18+**.

## For maintainers
From a submitted issue's code:

```sh
npm run community -- add "<share code>" --by "Name to credit"       # a pack
npm run community -- add-role "<role code>" --by "Name to credit"   # a role
```

- **Packs:** the tool writes `src/content/words/community/<lang>/<name>.json`.
- **Roles:** the tool checks the role for balance first, refuses one that would tip the game, and writes `src/content/roles/community/<name>.json`.
- `npm test` checks every file again.
- Read every word before merging: it ships to everybody.

File formats: [packs](https://github.com/UNKNOWN-X0/The-Long-Table/blob/main/src/content/words/community/README.md) · [roles](https://github.com/UNKNOWN-X0/The-Long-Table/blob/main/src/content/roles/community/README.md).
