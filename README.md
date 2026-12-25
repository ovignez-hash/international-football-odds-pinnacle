# ⚽ International Football Opening & Closing Odds — Pinnacle + 4 Books (free sample)

**Free sample: 20 matches out of 11,543, in the same 142 columns as the full file.**

The full file: 11,543 football matches from the World Cup, the Euro, the Champions League and 15 more international competitions, August 2016 to November 30, 2026. Opening and closing odds of Pinnacle (from September 2018), Bet365 (the whole period), Unibet (from April 2017), Betsson (from July 2022) and Betfair (from November 2023). One row per match: 1X2, Over/Under goals and Asian handicap, plus the half-time markets of Bet365, each price with the time it was recorded (UTC), next to the score.

⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/international-football-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=whop_readme_top)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/hethzg?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=readme_top) — monthly updates available

🎯 **Only need one competition?** The [Champions League](https://whop.com/oliviersportsdata/champions-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=one_champions_league_top) and the [Europa League](https://whop.com/oliviersportsdata/europa-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=one_europa_league_top) are also sold on their own: see [the table below](#one-competition-at-a-time).

---

## What's in this sample

| File | Content |
|---|---|
| `opening_closing_sample/International_Opening_Closing_Odds_Sample.csv` | 20 matches, 142 columns, UTF-8 with BOM |
| `opening_closing_sample/International_Opening_Closing_Odds_Sample.xlsx` | The same rows in Excel, typed |

Finals and late-stage games, at least one per competition.

```python
import pandas as pd
df = pd.read_csv("opening_closing_sample/International_Opening_Closing_Odds_Sample.csv", dtype={"Match_ID": str})
```

## The full file

|  |  |
|---|---|
| Matches | 11,543 |
| Competitions | 18 competitions |
| Prices | 552,973, decimal, each with its time (UTC) |
| Columns | 142 |
| Format | One CSV, one Excel workbook per competition, README, list of the fixtures left out |

- World Cup 2018 (64), 2022 (64) and 2026 (104)
- Euro 2020 (51) and Euro 2024 (51)
- Copa América, 2019, 2021 and 2024 (86)
- Africa Cup of Nations, 2017 to 2025 (240)
- AFC Asian Cup, 2019 and 2023 (102)
- UEFA Nations League, 2018/19 to 2026/27 (816)
- Champions League, 2016/17 to 2026/27 (1,462)
- Europa League, 2016/17 to 2026/27 (1,905)
- Conference League, 2021/22 to 2026/27 (800)
- Copa Libertadores, 2017 to 2026 (1,247)
- Copa Sudamericana, 2016 to 2026 (1,405)
- CONCACAF Champions Cup, 2016/17 to 2026 (364)
- AFC Champions League, 2016 to 2026/27 (1,205)
- CAF Champions League, 2016 to 2026/27 (1,452)
- FIFA Club World Cup, 2016 to 2025 (125)

## One competition at a time

These competitions are also sold on their own: one file for the match odds, another for the corners and cards. Monthly updates are available for each file.

| Competition | Opening & closing odds | Corners & cards odds |
|---|---|---|
| Champions League | [Whop](https://whop.com/oliviersportsdata/champions-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=one_champions_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/vcphjk?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=one_champions_league_gumroad) | [Whop](https://whop.com/oliviersportsdata/champions-league-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=corners_champions_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/iptnpx?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=corners_champions_league_gumroad) |
| Europa League | [Whop](https://whop.com/oliviersportsdata/europa-league-opening-closing-odds-pinnacle-4-books-2020-2026/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=one_europa_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/ytssnlx?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=one_europa_league_gumroad) | [Whop](https://whop.com/oliviersportsdata/europa-league-corners-cards-odds-pinnacle-2021-2026/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=corners_europa_league_whop) · [Gumroad](https://sportsdataolivier.gumroad.com/l/ltmlih?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=corners_europa_league_gumroad) |

- **Opening & closing odds**: from the 2020/21 season, Pinnacle, Bet365, 1xBet and Unibet at the opening and at the closing, Betfair Exchange at the closing. 1X2, Over/Under goals and Asian handicap, each price with its time (UTC). Free sample: [25 matches, 18 competitions](https://github.com/ovignez-hash/football-opening-closing-odds-by-league).
- **Corners & cards odds**: from the 2021/22 season, Pinnacle's opening and closing odds with their times, next to the count the bets were settled on. Free sample: [25 matches, 21 competitions](https://github.com/ovignez-hash/football-corners-cards-odds-pinnacle).
- This pack goes further back, to August 2016, and its five books are not exactly the same: Betsson and Betfair Sportsbook instead of 1xBet and Betfair Exchange.

## Coverage, book by book (full file)

Matches with a closing price, and median time of the first and last 1X2 price before kickoff.

| Book | From | 1X2 | Over/Under | Handicap | First price | Last price |
|---|---|---:|---:|---:|---:|---:|
| Pinnacle | Sep 2018 | 8,579 | 8,621 | 3,837 | 3 days | 2 minutes |
| Bet365 | Aug 2016 | 11,191 | 11,183 | 11,182 | 6 days | 22 minutes |
| Unibet | Apr 2017 | 10,110 | 10,152 | – | 2 days | 46 minutes |
| Betfair (Sportsbook) | Nov 2023 | 2,827 | – | – | 7 days | 9 minutes |
| Betsson | Jul 2022 | 4,554 | 3,732 | – | 42 hours | 7 minutes |

## Said plainly

Stated up front rather than discovered after paying.

- Not every bookmaker covers the whole period. Bet365: from August 2016. Unibet: from April 15, 2017. Pinnacle: from September 27, 2018, and from June 23, 2023 for the handicap. Betsson: from July 3, 2022. Betfair: from November 3, 2023.
- Known gaps, with no price or almost none: Pinnacle from August 22 to December 7, 2023; Betfair from October 22, 2024 to September 15, 2025. From late June to August 23, 2026, only Bet365 has prices, without its half-time 1X2. So for the World Cup 2026, Bet365 covers the 104 matches, the four other books only the group stage, in part.
- The opening is the first price recorded, not always the first one published. Median on the 1X2: Bet365 6 days before kickoff, Pinnacle 3 days, Betfair 7 days, Unibet 2 days, Betsson 42 hours.
- One opening and one closing price per market, not every move in between. No live odds.
- Betfair is the Sportsbook, not the Exchange: 1X2 only. Until December 17, 2025 the source recorded two Betfair price lists one after the other: only the main one, with the better prices, is used. Unibet and Betsson: 1X2 and Over/Under, no handicap.
- Half-time markets: Bet365 only. Over/Under from December 2016 (none from November 2019 to August 2020), 1X2 from January 2018, handicap from August 2020.
- Half-time score missing on 293 matches, nearly all in the older African and Asian club cups.
- 331 matches have no price at all: they stay in the file with their score.
- Bet365's Over/Under since October 26, 2025: the source often shifted the line by 0.25 goal. 44 openings and closings were corrected against Pinnacle and Betsson; 60 others could not be checked and are kept as published.
- Odds settle on the 90 minutes: extra time is in separate columns.
- The data starts on August 28, 2016, so the seasons under way on that date are incomplete. It runs through November 30, 2026.
- No corners, cards, player props or match statistics here: corners and cards are in [separate files, one per competition](#one-competition-at-a-time).

## One real match

PSG – Arsenal (Champions League final), May 30, 2026, kickoff 16:00 UTC, 1–1 after 90 minutes. Price of PSG to win:

| Book | Opening | at (UTC) | Closing | at (UTC) |
|---|---|---|---|---|
| Pinnacle | 2.20 | May 6, 21:23 | 2.52 | May 30, 15:58 |
| Bet365 | 2.05 | May 7, 00:07 | 2.45 | May 30, 15:35 |
| Unibet | 2.35 | May 28, 03:29 | 2.48 | May 30, 15:44 |
| Betfair | 2.20 | May 23, 16:08 | 2.40 | May 30, 15:46 |
| Betsson | 2.50 | May 30, 15:44 | 2.50 | May 30, 15:59 |

## Every price move, live odds, corners, stats: custom files

The other files of this repository show what I hold beyond the opening and the closing: every price move before and during the match, corners, line-ups, events, team and minute-by-minute statistics, bookmaker snapshots, on a few matches. They are not part of the opening & closing file: I deliver them as custom files.

The 5 bookmakers of the file are my own deliberate selection, made to keep it readable: other international and local bookmakers are available for many competitions, and you can keep only the countries, leagues, seasons and markets you need. Send your list (competitions, seasons, bookmakers, markets) to [contact@oliviersportsdata.com](mailto:contact@oliviersportsdata.com): I confirm the coverage first, then build the file from the same data, with the same checks.

## In this repository

| Path | What it is |
|---|---|
| `opening_closing_sample/` | The free 20-match sample of the opening & closing file |
| `sample/` | A few matches in the format of my custom files: every price move, live odds, corners, line-ups, events, statistics |
| `Intl_Verify_Before_You_Buy.ipynb` | Notebook on the timestamped data the custom files are cut from (October 2026) |

Also on [Hugging Face](https://huggingface.co/datasets/oliviersportsdata/International-Football-Timestamped-Odds-Pinnacle-Match-Stats), with a table viewer.

---

## Licence

Sample: free to explore and evaluate.
Full file: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

**This public sample is free. If you are evaluating a purchase, I can also prepare a short tailored sample once we have agreed on the scope and the price: up to 25 matches, either from a list of your choice or picked at random by me within the scope described in your message. Larger or multi-season custom extracts are paid services.**

A question before buying: contact@oliviersportsdata.com

---

👉 ⚽ **[→ Get the full dataset on Whop](https://whop.com/oliviersportsdata/international-football-opening-closing-odds/?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=whop_readme_bottom)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/hethzg?utm_source=github&utm_medium=repo&utm_campaign=intl_open_close&utm_content=readme_bottom) 👈

*Olivier Sports Data — From Chicken Area 🐔*
Hand-built historical sports market data.
