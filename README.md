<h1><img src=".github/banner.jpg" width="100%" alt="US Earnings Watcher. 17 confirmed, 3 unchecked. Alphabet 119,796 and Amazon 200,606, both confirmed."></h1>

2 AI agents read the results of US companies. One writes down the figures. The other checks each figure against the SEC filing. **On 26 October 2026 they read 5 companies: 17 figures confirmed, 0 wrong, 3 that could not be checked.**

[Open the dashboard](https://priest-mbai.github.io/earnings-extractor-assessor/)

I set it up for MGMT 6110 at SMU, with the course guide. The guide is in [GUIDE.md](GUIDE.md).

## How it works

1. **Fetch.** A GitHub Action asks the SEC for the new filings and keeps the answers in `sec_cache/`.
2. **Watcher, 6:07 AM.** It lists every company that filed results. For Alphabet, Amazon and Meta, and for 2 others picked at random, it writes down revenue, operating income, net income and earnings per share. Each figure comes with the exact words from the press release.
3. **Assessor, 6:37 AM.** It compares each figure with the company's own filing. The verdict is confirmed, mismatch or cannot check. It also checks whether the words of the management match the numbers.

The assessor never changes a figure. It only judges it, so both stay visible.

## What it does not do

- It never says buy, sell or hold. It is not investment advice.
- It often says "cannot check" on the first morning, because the full filing comes later than the press release.
- The agents last ran on 28 October 2026. Only the fetch still runs each day.

## Files

| File | What it is |
|---|---|
| `PROMPT_WATCH.md`, `PROMPT_ASSESS.md` | The job of each agent |
| `CLAUDE.md` | The rules for both |
| `tools/earnings.py` | The tool that fetches, saves and checks |
| `briefs/` | 1 brief for each agent, each day |
| `data/`, `sources/` | The figures, the verdicts and the saved press releases |
| `index.html` | The dashboard |

The first check is the second agent. The last check is a person.
