# Suit — Rock-Paper-Scissors vs. the House (Gno.land)

A small on-chain game built for the **Gnome Tavern** hackathon (DoraHacks).
Play rock-paper-scissors against the house; every round is recorded
on-chain, with a global scoreboard and a per-player score.

- **Live game (gnoweb):** https://gnoweb.onyx.testnets.gno.land/r/g1u538rkh3ly7kly3tdtccez396frqxtxvyd8aq7/suit
- **Realm path:** `gno.land/r/g1u538rkh3ly7kly3tdtccez396frqxtxvyd8aq7/suit`
- **Network:** Gno.land Onyx testnet (chain-id `onyx-1`)
- **Deploy tx:** `E50F31249D34FBE43CB2F7FE1D74CA91F3CFB3C53EC5C8275ADED1CD1C29FC60` (height 1,526,386)

## How to play

From the command line (needs `gnokey` and testnet GNOT):

```bash
gnokey maketx call \
  --pkgpath "gno.land/r/g1u538rkh3ly7kly3tdtccez396frqxtxvyd8aq7/suit" \
  --func "Play" --args "rock" \
  --gas-fee 1000000ugnot --gas-wanted 5000000 \
  --remote https://rpc.onyx.testnets.gno.land:443 \
  --chainid onyx-1 <your-key-name>
```

`Play` accepts `"rock"`, `"paper"`, or `"scissors"` (also `"r"`, `"p"`,
`"s"`, case-insensitive). It returns the round result, e.g.
`Round 6: you played rock, house played paper — lose!`

Read-only calls (no transaction needed):

- `Stats()` — global scoreboard (`Rounds / Players won / House won / Draws`)
- `ScoreOf(<address>)` — one player's score
- `LastRound()` — summary of the most recent round

Or just open the gnoweb link above — it renders the scoreboard live.

## How the house picks

The house pick is deterministic: `(block height + round number) % 3`.
Anyone can verify it, and it is therefore predictable. This is a fun
demo, not a betting game — playing is free apart from gas, and no money
is at stake (testnet GNOT only). Do not use this where unpredictable
randomness is required.

## Files

- `suit.gno` — the realm: game logic, scoreboard, per-player scores, `Render()`
- `suit_test.gno` — 7 tests (`gno test`, all passing)
- `gnomod.toml` — module `gno.land/r/g1u538rkh3ly7kly3tdtccez396frqxtxvyd8aq7/suit`

## Run the tests

```bash
gno test -v .
```

Tests: choice parsing (14 cases), all 9 outcome combinations, house-pick
determinism/range, full rounds end-to-end (single + multi-player), invalid
choice abort, and the `Render()` output. A note for Gno testers: a panic
from a cross-realm call cannot be caught with `recover()` — use the
`revive()` builtin instead (see `TestPlayInvalidChoice`).

## Played rounds (on-chain, verified)

| Round | Played | House | Result | Height |
|-------|--------|-------|--------|--------|
| 1 | rock | rock | draw | 1,526,400 |
| 2 | paper | paper | draw | 1,526,409 |
| 3 | scissors | scissors | draw | 1,526,412 |
| 4 | rock | rock | draw | 1,526,421 |
| 5 | scissors | scissors | draw | 1,526,431 |
| 6 | rock | paper | lose | 1,526,438 |

The five-draw streak is a quirk of the deterministic house pick: blocks
arrive ~5s apart and the submit cadence kept landing on the same
height residue, so the house cycled rock → paper → scissors in step with
the plays. Round 6 broke the streak.

Play tx hashes (uppercase hex): R1 `DDEE9B114D7489503A9D278D43B587519EF5DD8A45D03298E151228EC42FBC20`,
R2 `59705B0FD172D1C5F7559B8FD182AAF964E95F7CFDE3A9464A4F8F671AE9FE17`,
R3 `807FDD83DCB545E7D07E92BD33CFBF838A08FA80E917886ACF3E3FE66B922E12`,
R4 `B34DF5318906ACAB7926A80917CC00E48B7FBC00035908839443D38678F9A673`,
R5 `A34901604282ADAEF9CE13CDA3116A252719667796E991D3B906389767C1053F`,
R6 `9F8538DD62378BBD3FC8830D5C22FB4589C6CE255E2C89026D337B39DA20A7F5`.
Balance after the 6 rounds: 54.2233 GNOT (sequence 8).

## Costs (testnet)

- Deploy: ~30 GNOT (mostly the on-chain storage deposit for the code)
- One `Play` round: ~1–2.4 GNOT (gas + ~747 bytes storage)
