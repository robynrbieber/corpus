# 03-Minter_Setup
This vault uses a Templater user script called `minter` to generate sequential ARKs and increment the counter file:
- Counter file: `00-09-System/09-Registry/09.01-Counters.md` [[09.01-Counters]]

## Where the script lives
Per your workspace rule (no code files inside Obsidian vaults), the script is stored here (in the Obsidian script file location):
- `/Users/robynbieber/Obsidian-Vaults/code-files/history-research-writing/corpus-tools/minter.js`

## Templater configuration
1. In Obsidian → Settings → Templater, set **Script files folder location** to the folder containing `minter.js` (or copy that file into whatever folder you already use for Templater scripts).
2. Ensure templates can call the function as:

- `<% tp.user.minter(tp, "source") %>`
- `<% tp.user.minter(tp, "event") %>`
- `<% tp.user.minter(tp, "person") %>`
- `<% tp.user.minter(tp, "place") %>`
- `<% tp.user.minter(tp, "object") %>`


