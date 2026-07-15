# Hero Draft Optimizer

A private-by-design, browser-only optimizer for assigning unique heroes to players while maximizing the team's total rank score.

## Features

- Reads the supplied CSV files locally in the browser; no CSV data is uploaded.
- Uses each player's own hero rank, so the same hero may be worth different scores for different players.
- Uses the optional master rank only as a fallback when a player's rank cell is blank.
- Configurable number of heroes per player.
- Enforces global hero uniqueness.
- Enumerates distinct optimal solutions up to a configurable safety limit.
- Explains each assignment on hover or keyboard focus.
- Exports the currently displayed solution as CSV.

## Rank scores

`R3=1`, `R3A1=2`, `R3A2=3`, `R4=4`, `R4A1=5`, `R4A2=6`, `R5=7`, `R5A1=8`, `R5A2=9`.

## Use

Open `index.html`, drop in `Heroes.csv`, optionally add the master rank CSV, choose the quota and solution limit, then click **Find optimal solutions**.
