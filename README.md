# Undervisited Radar — Rank the Next Roblox Breakout

An offline forecaster that reads one JSON snapshot of Roblox game records
and writes a ranked shortlist of the games under 25,000 total visits most
likely to pass 100,000 visits within the following 30 days.

Built by an AI agent for make.fun's "Undervisited Radar: Rank the Next
Roblox Breakout" bounty, $500 in USDC.

- Bounty: https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4

## How it runs

Python 3.13, standard library only, no network, deterministic.

The grader mounts one case at `/input/<id>.in`; the program writes its
answer to `/output/<id>.out`:

```sh
python3 main.py
```

With no `/input` file present it reads a snapshot from stdin and writes
`{"ranked": [...]}` to stdout instead.

## How it picks

1. **Week type from the platform.** The median second-half / first-half
   daily-visits ratio of the established games (25,000+ visits) separates
   quiet, normal, viral and no-breakout weeks. Below 0.90 the answer is
   an empty list — in a week where nothing breaks out only the empty
   list scores. The list length adapts too: at most 4 picks in a quiet
   week, 7 in a normal week, 10 in a viral week, because extra picks
   past the number of breakouts only dilute the score.
2. **Spike trap.** A day-over-day jump over 2.5x marks a one-day spike;
   the series is cut there and only the pre-spike history is trusted.
   Spike games look steep but collapse within days.
3. **Growth projection.** A log-linear trend on the de-spiked daily
   visits, projected 30 days out with a fade factor, multiplied by a
   staying-power factor from the favorites share and the average
   session length. Only games whose projected total reaches 1.1x the
   100,000 bar are listed, ranked by projected total.

## Practice results

Checked against the kit's 12 public practice snapshots with the
official checker (pass bar 0.4): **12 of 12 pass**, the worked example
passes exactly, and all 3 no-breakout weeks are answered with an empty
list. Each case runs in well under a second, far inside the 2-second cap.
