# Wego Earnings Digest

Travel companies say a lot on their earnings calls, and most of it doesn't matter to a competitor. This reads the call transcripts and writes a short brief on each company, where every point has the exact quote, who said it, and one line on what it means for Wego.

I made it for my interview for a NOC role at Wego.

To just read the result, open [`Wego_Earnings_Digest_2026Q1.pdf`](./Wego_Earnings_Digest_2026Q1.pdf).

## Companies in it

| Company | Quarter | Call date |
|---|---|---|
| Booking Holdings | Q1 2026 | 28 April 2026 |
| Expedia | Q4 2025 | 12 February 2026 |
| MakeMyTrip | Q3 FY2026 | 21 January 2026 |
| Tripadvisor | Q4 2025 | 12 February 2026 (only part of the call is word for word) |
| Trip.com | Q4 2025 | Not done. I didn't have the transcript. |

## How it works

1. `extract` reads a transcript and pulls out the quotes that matter, with the speaker.
2. `synthesize` turns those quotes into a brief for one company.
3. `compose` joins the briefs and writes a five-point summary on top.

A model does the reading and writing through OpenRouter, so check a quote against the transcript before you use it anywhere.

## Run it

```bash
git clone https://github.com/subhankarshukla04/wego-earnings-digest.git
cd wego-earnings-digest
make install
cp .env.example .env    # put your OpenRouter key in here
make synthesize
make compose            # writes output/digest_2026Q1.md
```

This works from the quotes already saved in `transcripts/`. The full transcripts aren't in the repo, so to run `make extract` (or `make digest`, which does all three steps) you first have to add the text files yourself. `raw/README.md` says which ones.

There's also a small website that shows the briefs:

```bash
.venv/bin/pip install flask markdown
.venv/bin/python web/app.py    # http://127.0.0.1:5057
```

## Where things are

- `scripts/`: the three steps, plus a check that reviews a brief and fixes weak points
- `prompts/`: what the model is told at each step
- `transcripts/`: the quotes pulled from each call
- `output/`: the finished briefs
