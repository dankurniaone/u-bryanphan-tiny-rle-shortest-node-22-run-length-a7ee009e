# Tiny RLE: Shortest Node 22 Run-Length Encoder Wins

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/dankurniaone/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/dankurniaone/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

[Bounty page](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

## What it is

A run-length encoder in a single `main.ts` — **173 bytes**, written for Node 22. Run-length encoding compresses a run of repeated characters into a count plus the character, so `aaabbc` becomes a shorter `3a2b1c`-style form instead of repeating every character.

## Run it

```sh
node main.ts
```

`main.ts` is a code-size entry: running it standalone exits cleanly with no output. The encoder itself lives in those 173 bytes — import the file to use it, don't expect a CLI.
