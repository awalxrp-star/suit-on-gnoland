# Rock-Paper-Scissors vs. the House — Gno.land

A rock-paper-scissors (suit) game vs. the house, built as a realm on [Gno.land](https://gno.land) for the **Gnome Tavern** hackathon on DoraHacks.

## Live deployment (Onyx testnet)

- **Play it:** https://gnoweb.onyx.testnets.gno.land/r/g1u538rkh3ly7kly3tdtccez396frqxtxvyd8aq7/suit
- **Realm:** `gno.land/r/g1u538rkh3ly7kly3tdtccez396frqxtxvyd8aq7/suit`
- **Deploy tx:** `E50F31249D34FBE43CB2F7FE1D74CA91F3CFB3C53EC5C8275ADED1CD1C29FC60` (height 1,526,386)

## How to play

Call `Play("rock" | "paper" | "scissors")` on the realm. The house pick is
deterministic — `(block height + round number) % 3` — so it is verifiable and
therefore predictable. This is a fun demo, not a betting game. Every round is
recorded on-chain: a global scoreboard (rounds / players won / house won /
draws) plus a per-player score map.

Read-only: `Stats()`, `ScoreOf(<address>)`, `LastRound()`.

## Repo layout

- `suit/` — the realm (`suit.gno`), its tests (`suit_test.gno`, 7/7 passing),
  `gnomod.toml`, and a full README.
- `suit-web/` — a simple static frontend linking to the live game.

## Tech

Gno (interpreted deterministic Go) on the Gno.land Onyx testnet (chain `onyx-1`).
