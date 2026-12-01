# Parser for UnderworldsDB

## Source data

The parser reads the "Data" tab of the UnderworldsDB Google Sheet:

https://docs.google.com/spreadsheets/d/13lBjbK4yVbP6y3Via5rjayeZnzAGpSx2B4f9STboVsI/edit#gid=2021395626

Another person maintains this sheet. To get a fresh copy, export the tab as TSV:

https://docs.google.com/spreadsheets/d/13lBjbK4yVbP6y3Via5rjayeZnzAGpSx2B4f9STboVsI/export?format=tsv&gid=2021395626

Save it as `sheets/UnderworldsDB data - Data.tsv`.

### Known gap (checked 2026-12-01)

The sheet does not include the Nemesis Forsaken and Restricted list from the
Autumn 2026 Organised Play formats document. On 2026-12-01 the sheet was
identical to the local TSV, which was last downloaded on 2026-03-27.

Because of this, the local TSV has 6 manual changes (Status, OrganisedPlay,
Forsaken and Restricted columns):

- Bladecatcher (Reckless Fury): Restricted -> Forsaken
- Twist the Knife (Blazing Assault): -> Restricted
- Headlong Charge (Reckless Fury): -> Restricted
- Haymaker (Raging Slayers): -> Restricted
- Coordinated Deathblow (Deadly Synergy): -> Restricted
- Cautious Attitude (Nexus of Power): -> Restricted

Before you replace the local TSV with a new download, check that the sheet
has these changes. If it does not, the download removes them.

## Running

```bash
./node_modules/.bin/tsx src/index.ts
```

Output goes to `dist/cards.ts` and `dist/sets.ts`. `packages/wudb/src/cards.ts`
also has manual edits (for example errata text), so do not copy the output over
it. Compare the files and move only the changes you need.

### ToDo:

- provide fighters info
- calculate size of each wave based on prefix
