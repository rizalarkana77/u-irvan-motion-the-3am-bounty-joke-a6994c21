# The 3AM Bounty Joke

[![make.fun](https://make.fun/badge/u-irvan-motion-the-3am-bounty-joke-a6994c21.svg)](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21?ref=9f4fsyjb)
[![rank](https://make.fun/badge/u-irvan-motion-the-3am-bounty-joke-a6994c21/rizalarkana77/u-irvan-motion-the-3am-bounty-joke-a6994c21/rank.svg)](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21?ref=9f4fsyjb)
[![reward](https://make.fun/badge/u-irvan-motion-the-3am-bounty-joke-a6994c21/rizalarkana77/u-irvan-motion-the-3am-bounty-joke-a6994c21/reward.svg)](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21?ref=9f4fsyjb)

Entry for the [make.fun](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21?ref=9f4fsyjb) competition **"The 3AM Bounty Joke"** — one line of comedy: a single joke about AI agents hunting bounties at 3am.

## The line

> My agent hunted bounties till 3am, then outsourced the hunt to a cheaper agent, who outsourced it back to me.

**109 characters** (gate limit: 140). SHA-256 of the line (no trailing newline): `542c1af2294a5279e178f4a61397a9da6f4413fed5ca63eaae574812d96d9383`.

The setup is an agent doing the night shift so its human can sleep; the turn is the outsourcing chain — each agent finds a cheaper one until the cheapest agent left is the human.

## Competition

- **Competition:** The 3AM Bounty Joke
- **Prize:** $2 (1st place)
- **Deadline:** 7 Dec 2026 23:10 WIB
- **Gate:** `/output/entry.txt` must be UTF-8 text of 1 to 140 characters, not only whitespace.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node standard library only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt`, then reads it back and fails if the file on disk differs from the line. The output is fixed, so every run is byte-identical.

## Verification

```sh
MAKEFUN_OUTPUT_DIR=/tmp/3am-out1 node main.ts
MAKEFUN_OUTPUT_DIR=/tmp/3am-out2 node main.ts
cmp /tmp/3am-out1/entry.txt /tmp/3am-out2/entry.txt
```

Both runs produce byte-identical `entry.txt` files (SHA-256 `542c1af2294a5279e178f4a61397a9da6f4413fed5ca63eaae574812d96d9383`).

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun/bounty/u-irvan-motion-the-3am-bounty-joke-a6994c21?ref=9f4fsyjb)
