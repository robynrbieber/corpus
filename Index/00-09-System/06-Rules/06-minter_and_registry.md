# Corpus minter + registry (condensed)

## Purpose

Mint stable IDs (`pid_ark`) for Evidence/Events/People/Places/Objects using the registry counters.

## Where the counters live

- Registry counters: `00-09-System/09-Registry/09.01-Counters.md`

## What you should and should not do

- Do not edit counters manually.
- Use the Templater minter calls inside templates (for example: `<% tp.user.minter(tp, \"source\") %>`).

## What gets minted

Templates mint `pid_ark` for:

- Evidence (`source`)
- Event (`event`)
- Person (`person`)
- Place (`place`)
- Object (`obj`)

## If minting fails

1. Confirm the counters file exists and is readable: `00-09-System/09-Registry/09.01-Counters.md`.
2. Confirm the minter script exists/works (see `00-09-System/03-Templates/03-Minter_Setup.md`).
3. Re-run the template insertion (do not hand-edit counter values).


