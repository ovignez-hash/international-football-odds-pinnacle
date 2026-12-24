# Football custom files: free sample (20 matches)

These 20 matches show the tables I deliver as **custom files**: every price move before and during the match, opening and
closing prices with their times, corners, snapshots of other bookmakers, team statistics, line-ups, events and minute-by-minute
statistics. All tables join on `Match_ID`.

**The file on sale for International Football is a different one**: one row per match, with the opening and closing odds of Pinnacle, Bet365,
Unibet, Betfair and Betsson. Its free sample is in `../opening_closing_sample/`: **[→ Get the opening & closing file on Whop](https://whop.com/oliviersportsdata/international-football-opening-closing-odds/?utm_source=github&utm_medium=sample_readme&utm_campaign=intl_open_close&utm_content=whop_custom_files)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/hethzg?utm_source=github&utm_medium=sample_readme&utm_campaign=intl_open_close&utm_content=custom_files).

**To order the tables of this folder**, send your list (competitions, seasons, bookmakers, markets) to
contact@oliviersportsdata.com: I confirm the coverage first, then build the file from the same data, with the same checks.

| Match_ID | Code | Edition | Stage | Kickoff_UTC (date) | Match | Result |
|---|---|---|---|---|---|---|
| 9558178 | UEFA_CL | 2024/25 | Round of 16 | 2025-03-12 | Atletico Madrid - Real Madrid | 1-0 · 1-0 aet · 2-4 pens · agg 2-2 |
| 11854567 | UEFA_CL | 2025/26 | Final | 2026-05-30 | PSG - Arsenal | 1-1 · 1-1 aet · 4-3 pens |
| 11858974 | UEFA_EL | 2025/26 | Final | 2026-05-20 | SC Freiburg - Aston Villa | 0-3 |
| 10583630 | UEFA_ECL | 2025/26 | League Phase | 2025-10-23 | HNK Rijeka - Sparta Prague | 1-0 |
| 11858975 | UEFA_ECL | 2025/26 | Final | 2026-05-27 | Crystal Palace - Rayo Vallecano | 1-0 |
| 10058940 | UEFA_NL | 2024/25 | Final | 2025-06-08 | Portugal - Spain | 2-2 · 2-2 aet · 5-3 pens |
| 3741451 | EURO_2020 | 2020 | Final | 2021-07-11 | Italy - England | 1-1 · 1-1 aet · 3-2 pens |
| 8481075 | EURO_2024 | 2024 | Final | 2024-07-14 | Spain - England | 2-1 |
| 828218 | WC_2018 | 2018 | Final | 2018-07-15 | France - Croatia | 4-2 |
| 6025486 | WC_2022 | 2022 | Final | 2022-12-18 | Argentina - France | 2-2 · 3-3 aet · 4-2 pens |
| 12236232 | WC_2026 | 2026 | Final | 2026-07-19 | Spain - Argentina | 0-0 · 1-0 aet |
| 10253281 | FIFA_CWC | 2025 | Final | 2025-07-13 | Chelsea - PSG | 3-0 |
| 10915678 | LIBERTA | 2025 | Final | 2025-11-29 | Palmeiras - Flamengo | 0-1 |
| 10915168 | SUDAM | 2025 | Final | 2025-11-22 | Lanus - Atletico Mineiro | 0-0 · 0-0 aet · 5-4 pens |
| 8481775 | COPA_AM | 2024 | Final | 2024-07-15 | Argentina - Colombia | 0-0 · 1-0 aet |
| 11856713 | CONCACAF | 2026 | Final | 2026-05-31 | Toluca - Tigres UANL | 0-0 · 1-1 aet · 6-5 pens |
| 11781079 | AFC_CL | 2025/26 | Final | 2026-04-25 | Al Ahli Jeddah - Machida Zelvia | 0-0 · 1-0 aet |
| 7802429 | AFC_ASIA | 2023 | Final | 2024-02-10 | Jordan - Qatar | 1-3 |
| 11797845 | CAF_CL | 2025/26 | Final | 2026-05-24 | FAR Rabat - Mamelodi Sundowns | 1-1 · agg 1-2 |
| 11271497 | CAF_AFCON | 2025 | Final | 2026-01-18 | Senegal - Morocco | 0-0 · 1-0 aet |

## Files

| File | Rows here | One row per | Format |
|---|---|---|---|
| Intl_Matches.csv / .xlsx | 20 | match | CSV + XLSX |
| Intl_Opening_Closing_Odds.csv / .xlsx | 20 | match: opening and closing price with its time, per bookmaker and market, corners included | CSV + XLSX |
| Intl_Team_Stats.csv / .xlsx | 40 | match x team | CSV + XLSX |
| odds_timestamped/Intl_Odds_Timestamped_<CODE>.csv.gz | 59,739 | price update (bookmaker x market x time) | 18 gzip CSV |
| bookmaker_snapshots/Intl_Bookmaker_Snapshots_<CODE>.csv.gz | 1,300 | snapshot of another bookmaker (match x book x market x snapshot) | 18 gzip CSV |
| events/Intl_Events_<CODE>.csv.gz | 1,171 | match event | 18 gzip CSV |
| lineups/Intl_Lineups_<CODE>.csv.gz | 902 | player in a match squad | 18 gzip CSV |
| minute_stats/Intl_Minute_Stats_<CODE>.csv.gz | 9,485 | statistic x team x minute | 18 gzip CSV |

Load in pandas: `pd.read_csv("Intl_Matches.csv", dtype={"Season": str, "Match_ID": str})`. The `.csv.gz` files are read directly.
Comma-separated, UTF-8 with BOM, "." decimals.

## Corrected on December 24, 2026

- 169 timestamped quotes out of 62,829 are taken out or corrected: old prices sent again during the match, and Bet365 totals listed under a line 0.25 goal off.
- Betfair: until December 17, 2025 the source recorded two price lists one after the other. Only the main one, with the better prices, is kept: 2,946 quotes are taken out, and the closing price is corrected on 3 matches.
- Corrected prices or times: Bet365 closing on 1 match.
- Left empty because the price was too old or contradicted by the other bookmakers: Unibet closing on 1 match.
- 216 snapshots of the other bookmakers out of 1,370 are taken out or corrected: a sign reversed on the handicap, a book whose feed had become unreliable, or a time counted from a wrong kickoff.
- Kickoff of Atletico Madrid - Real Madrid: the match was played on March 12, 2025; the time was wrong at the source.
- Team statistics: 14 values on 5 matches are left empty or corrected: 0-0 and 50-50 written by default when nothing was recorded, or a record that stopped before the end.

## Rules applied to every cell

- **Times** are ISO 8601 UTC with the T and the Z (`2026-09-20T15:30:00Z`), plus a Unix epoch column.
  Excel and LibreOffice keep this form as text: it is never converted into a local date.
- **No cell that a spreadsheet can rewrite.** Scores, minutes and shoot-outs are separate integer columns
  (never "1-0", "90+2" or "73:02"). Formations are digits: `4231` means 4-2-3-1, `442` means 4-4-2
  ("4-4-2" in a cell becomes 04/04/2002 in French Excel). Handicap lines are decimals (`-0.25`, never "0.0,-0.5").
  Editions are `2016/17` or `2019`. Leading "-", "+", "=" or "@" are removed from names.
- Every cell of every file was audited against these Excel conversion patterns at write time: **0 risky cells**.
- **Empty cell = absent from the source, or not proven.** Nothing is imputed, interpolated or averaged across bookmakers.
- A suspended price ("-") is an empty cell with `Suspended = 1`: kept, not deleted.

## Pre-match, in-play and closing

- A quote is **Pre-match** when it carries no score AND was recorded before the kickoff anchor K. Everything
  else is **In-play**.
- **K** is the scheduled kickoff. When Bet365's live clock (tick time minus its minute, minutes 1 to 15) shows
  that the match started before the scheduled time, K is that start minus 2 minutes. Without a Bet365 live clock,
  K is also bounded by the first quote that carries a score, minus 2 minutes. K is never later than the scheduled
  kickoff, so a delayed kickoff closes the market at the scheduled time.
- **Opening** = first valid pre-match quote, **Closing** = last valid pre-match quote, per bookmaker and market,
  each with its own time. A closing price is never an in-play price.
- The source records a quote when the price changes. A `_Close_Time` hours before kickoff therefore means the
  price did not move after that time, or that the bookmaker stopped quoting the market: the data cannot tell the
  two apart. Compare the `_Close_Time` columns before comparing closing prices across books.
- **Closing prices are compared with the other bookmakers.** One that is too old, or contradicted by them, is left empty
  rather than wrong.
- **Prices that cannot exist are taken out** (wrong margin, impossible line), and so are the old prices that the feed sends
  again during a match.
- **Bet365's full-time total since October 26, 2025**: the feed often gives the same two prices a second time, under a line
  0.25 goal off. The wrong one is taken out when Pinnacle or Betsson prove it at the same moment.

## Other bookmakers: snapshots, not closing prices

`Intl_Bookmaker_Snapshots_<CODE>` adds the bookmakers that are not in the main tables. The records keep only three
snapshots per bookmaker and market (the first price, one around kickoff, the last one): this table delivers the first price
when it is pre-match (`Open`) and the latest snapshot that is still pre-match (`Last_Pre_Match`: no score, no match clock,
taken before the scheduled kickoff). **It is a dated snapshot, not a closing price**: check `Minutes_Before_Kickoff` before
comparing. Handicaps published with the sign reversed and 1X2 prices in the wrong order are put right, or left out when
nothing proves the right order.

## Column dictionary

### Intl_Matches

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Competition_Code` | UEFA_CL, UEFA_EL, UEFA_ECL, UEFA_NL, EURO_2020, EURO_2024, WC_2018, WC_2022, WC_2026, FIFA_CWC, LIBERTA, SUDAM, COPA_AM, CONCACAF, AFC_CL, AFC_ASIA, CAF_CL, CAF_AFCON. |
| `Confederation / Competition / Team_Type` | UEFA, FIFA, CONMEBOL, CONCACAF, AFC or CAF; competition name; Club or National (national teams). |
| `Edition` | Edition of the competition: 2016/17 form for seasons across two years (stays text in Excel), a single year otherwise (2019). The official edition, not the calendar year: the 2021 Africa Cup of Nations played in January 2022 is edition 2021. |
| `Stage` | Group Stage, League Phase (UEFA 2024/25 on, Nations League), League Stage (AFC Champions League Elite), preliminary rounds, Round of 32, Knockout Round Play-offs, Round of 16, Quarter-finals, Semi-finals, Third Place, Fifth Place, Final, Nations League play-offs and play-outs. |
| `Round` | Matchday number in a group or league stage; empty in knockout rounds. |
| `Leg` | 1 or 2 in a two-legged tie; empty for a single match and in group or league stages. |
| `Kickoff_UTC / Kickoff_Epoch` | Scheduled kickoff, ISO 8601 UTC and Unix seconds. |
| `Home_Team_ID / Home_Team / Home_Team_Country (Away_...)` | Source team id (text), team name, team country as the source's 2-letter code. |
| `Home_Goals_HT / Away_Goals_HT` | Half-time score. |
| `Home_Goals_90 / Away_Goals_90` | Score after 90 minutes plus added time: the score 1X2, handicap and total markets settle on. |
| `Result_90` | H, D or A after 90 minutes. |
| `Extra_Time / Home_Goals_AET / Away_Goals_AET` | 1 when extra time was played; then the score after extra time (cumulative). |
| `Penalty_Shootout / Home_Penalties / Away_Penalties` | 1 when the match ended with a penalty shoot-out; then the shoot-out score. |
| `Home_Aggregate / Away_Aggregate` | Aggregate score of a two-legged tie, when the source gives it. |
| `Home_Table_Position / Away_Table_Position` | Positions in the competition table given by the source for the match (group or league stage). |
| `Home_Formation / Away_Formation` | Formation as digits: 4231 = 4-2-3-1, 442 = 4-4-2. |
| `Home_Manager / Away_Manager / Referee / Referee_Country` | Names as given; country as a 2-letter code. |
| `Stadium / Stadium_City / Stadium_Country / Stadium_Capacity` | Venue as given by the source. |
| `Stadium_Latitude / Stadium_Longitude` | Venue coordinates (decimal degrees). |
| `Neutral_Venue` | 1 when the stadium's country is not the home team's country, 0 when it is, empty when one of the two is unknown (rule below). |
| `Has_Lineups / Has_Minute_Stats / Has_Match_Stats` | 1 when the table holds both starting elevens / minute-by-minute statistics / team statistics. |

### Intl_Opening_Closing_Odds

| Column | Meaning |
|---|---|
| `Match_ID ... Neutral_Venue` | Identity and result of the match, copied from Intl_Matches so the file stands alone. |
| `{Book}_{Market}_Open_*` | Opening: first valid pre-match quote of that bookmaker and market (no suspended, empty, out-of-range or unreadable price; valid line for handicaps and totals). |
| `{Book}_{Market}_Close_*` | Closing: last valid pre-match quote. Never an in-play quote. |
| `*_Home / *_Draw / *_Away` | 1X2: home win, draw, away win. Asian handicap: home side and away side. |
| `*_Line` | Handicap line of the HOME team, or total line, as a decimal; split lines averaged (0.0,-0.5 -> -0.25). |
| `*_Over / *_Under` | Over and Under the line. |
| `*_Open_Time / *_Close_Time` | Time of the opening / closing quote, ISO 8601 UTC. |
| `Empty cells` | No valid pre-match quote for that bookmaker and market on that match. |

### Intl_Team_Stats

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Two rows per match: Home and Away. |
| `Goals ... Action_Areas` | Full-match totals as given by the source (29 statistics, including Possession_Pct, Shots_On_Target, Dangerous_Attacks, Corners, Corners_HT, Yellow_Cards, Red_Cards, xG). Empty when the source does not give that statistic for the match. After extra time the totals include it (Goals = score after extra time; shoot-outs excluded). |

### Intl_Odds_Timestamped_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). |
| `Book` | Bet365, Pinnacle, Unibet, Betfair (Sportsbook), Betsson. |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals, FT_Total_Corners, HT_1X2, HT_Asian_Handicap, HT_Total_Goals, HT_Total_Corners (HT = first half). |
| `Phase` | Pre-match or In-play (rule below). |
| `Timestamp_UTC / Epoch` | Time the price was recorded, ISO 8601 UTC and Unix seconds. |
| `Minute / Second` | Match clock given by the bookmaker at that quote (integers). Unibet and Betsson give mm:ss; empty pre-match and when the bookmaker gives a non-numeric clock. |
| `Score_Home / Score_Away` | Score at that quote (integers); empty pre-match and when the bookmaker sends a partial score. |
| `Corners_Home / Corners_Away` | Corner count at that quote, corner markets only. |
| `Line` | Handicap line of the HOME team, or total line (decimal). Empty for 1X2. |
| `Price_Home / Price_Draw / Price_Away / Price_Over / Price_Under` | Decimal prices. Empty when suspended, absent, out of range or unreadable. |
| `Suspended` | 1 when the bookmaker showed the market suspended at that quote, else 0. |

### Intl_Bookmaker_Snapshots_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID` | Source event id (text). The key shared by every table. |
| `Book` | Bookmaker name exactly as the source spells it (37 books). The product's 5 books (Bet365, Pinnacle, Unibet, Betfair, Betsson) are not repeated here: their full price histories are in Odds_Timestamped. |
| `Market` | FT_1X2, FT_Asian_Handicap, FT_Total_Goals (full time). |
| `Snapshot` | Open = the first price the source kept for that book, when it is pre-match. Last_Pre_Match = the latest of the source's three snapshots (first price, around kickoff, last price) that is still pre-match; it can be the same tick as Open. NOT a guaranteed closing price: see Minutes_Before_Kickoff. |
| `Timestamp_UTC` | Time of the snapshot, ISO 8601 UTC. |
| `Epoch` | Same instant, Unix seconds. |
| `Minutes_Before_Kickoff` | Whole minutes between the snapshot and the scheduled kickoff (always >= 0). |
| `Line` | Handicap (home team's line) or total line, decimal; split lines averaged. Empty for 1X2. |
| `Price_Home` | Decimal price, home win (1X2) or home handicap side (AH). |
| `Price_Draw` | Decimal price of the draw (1X2 only). |
| `Price_Away` | Decimal price, away win (1X2) or away handicap side (AH). |
| `Price_Over` | Decimal price of Over the line (FT_Total_Goals). |
| `Price_Under` | Decimal price of Under the line (FT_Total_Goals). |

### Intl_Events_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Event_Order` | Source event id; position of the event in the source timeline (gaps = summary lines not delivered). |
| `Minute / Added_Time` | Match minute and added time (90+3 -> 90 and 3), integers. |
| `Event_Type` | Goal, Assist, Yellow Card, Red Card, Substitution, Corner, Shot On Target, Shot Off Target, Offside, Race To Corners, Missed Penalty, Penalty Shootout Scored, Penalty Shootout Missed. |
| `Type_Ordinal` | The source's match-wide count for that event type (1st, 2nd...); a team's kick number in a shoot-out. |
| `Team_Side / Team` | Home or Away, and the team name as written in the event. |
| `Player / Player_2` | Substitution: player on / player off. Goal: scorer / assist provider. |
| `Race_Target` | N in 'Race to N corners'. |
| `Detail` | Goal type: Shot, Header, Penalty, Own Goal, Free Kick. |
| `Extra_Time` | 1 when the source tags the event 'ET'. The tag marks extra time, but the source also puts it on some events of second-half added time: use Minute / Added_Time to tell them apart. |

### Intl_Lineups_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Team_ID / Team` | Match and team. |
| `Starter` | 1 = starting eleven, 0 = substitute. |
| `Lineup_Order` | Order in the source's team sheet. |
| `Player_ID / Player / Player_Country` | Source player id (text), name, 2-letter country code. |
| `Shirt_Number` | Shirt number. |
| `Position / Position_Group` | Position as given (Goalkeeper, Defender, Midfielder, Forward and detailed roles) and its group. |

### Intl_Minute_Stats_<CODE>

| Column | Meaning |
|---|---|
| `Match_ID / Side / Stat` | Match, team side and statistic (Attacks, Dangerous_Attacks, Possession_Pct, Shots_On_Target, Corners, Goals...). |
| `Minute / Value` | Match minute and the running value at that minute: cumulative count, or running percentage for Possession_Pct, Passing_Accuracy and Crossing_Accuracy. |
| `Timestamp_UTC / Epoch` | Time the value was recorded. |

## Licence and contact

- This sample is free to explore and evaluate. Do not resell or redistribute the files.
- Custom files: single-user commercial licence. Use the data as you wish, including the models, predictions and products you sell.
- A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier - Olivier Sports Data, From Chicken Area 🐔
