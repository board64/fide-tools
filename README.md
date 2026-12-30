# Board64 FIDE tools

Two free command-line tools for individual Swiss tournaments under the FIDE Dutch rules of 2026,
on the same pairing and tie-break engine as [Board64](https://board64.app):

- **PTC**, the Pairings and Tie-Breaks Checker: reads a tournament report, pairs every round
  again, calculates the standings and lists what differs.
- **RTG**, the Random Tournament Generator: writes complete simulated tournaments as TRF26.

They need no account, work offline and send nothing.

## Download

Get the archive for your system from [Releases](https://github.com/board64/fide-tools/releases):
Linux or Windows, 64-bit Intel or AMD. Unpack it and keep its two programs in the same folder.
`SHA256SUMS` holds the checksum of each archive.

## Use

On Windows, write `.\board64-fide-tools.exe` instead of `./board64-fide-tools`.

```sh
# Check a report in TRF26, TRF16 or TRF06
./board64-fide-tools ptc tournament.trf --final-tie-policy shared

# Generate a tournament; the same seed always gives the same one
./board64-fide-tools rtg --seed 1000 --format trf --output tournament.trf

# The exact version
./board64-fide-tools version
```

The checker prints JSON. `valid` is `true` when nothing differs, and the exit code is then 0; it
is 1 when something differs, and 2 or more when the check could not be done.

`--final-tie-policy` says how the tournament settles players still tied after the last tie-break:
`shared`, or `draw-lots` with `--lot-order`.

Each command lists its flags with `--help`.

## Try it

Two invented tournaments of 12 players come in `examples`:

- `correct.trf`: the checker answers `"valid":true`.
- `wrong-pairing.trf`: the same tournament with two games of round 5 swapped. The checker answers
  `"valid":false`, names both games and the ranks that change, and exits 1.

```sh
./board64-fide-tools ptc examples/wrong-pairing.trf --final-tie-policy shared
```

## Status

These tools have not received FIDE acceptance. The pairing helper is
[bbpPairings](https://github.com/BieremaBoyzProgramming/bbpPairings), by Jeremy Bierema, with
Board64's changes, under the Apache License 2.0: see [NOTICE](NOTICE).

## Terms

Free to use and to share unchanged, not to sell or modify: see [LICENSE](LICENSE). Third-party
parts keep their own licenses, which each archive carries. This repository holds the programs, not
their source code, except the correction to bbpPairings in `patches`, which is another author's.
