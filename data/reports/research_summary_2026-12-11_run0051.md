# Research summary — 2026-12-11 (update run 51)

All figures are poll observations or conditional calculations. Nothing here is a forecast or a statement about who will win.

## Sources checked

| Source | Status | Rows | Note |
|---|---|---|---|
| medsl_president | ok | 4714 |  |
| medsl_senate | ok | 3352 |  |
| medsl_house | skipped | 0 | Dataverse requires a guestbook form; place the file in data/manual/1976-2024-house.tab to enable House backtests |
| fte_raw_polls | ok | 18109 | historical (1998–2022) |
| fte_2024_pres_averages | ok | 12666 | 2020 full cycle; 2024 through 2024-09-12 |
| wikipedia_house_districts | ok | 435 | https://en.wikipedia.org/w/index.php?title=2026_United_States_House_of_Representatives_elections&oldid=1390836392 |
| wikipedia_current_senators | ok | 100 | https://en.wikipedia.org/w/index.php?title=List_of_current_United_States_senators&oldid=1390821314 |
| wikipedia_current_governors | ok | 50 | https://en.wikipedia.org/w/index.php?title=List_of_current_United_States_governors&oldid=1390601615 |
| wikipedia_party_divisions | ok | 52 | https://en.wikipedia.org/w/index.php?title=Party_divisions_of_United_States_Congresses&oldid=1389270708 |
| wikipedia_polls | ok | 1924 | 1924 valid, 14 rejected, 190 aggregator rows; 168 new, 0 revised, 285 removed |
| wikipedia_district_results | ok | 20 | ME/NE presidential results by district |
| census_cvap | ok | 255 |  |
| fec_candidates | ok | 308 | 2026 Senate candidates |

## Poll changes since the previous update

New: 168 · Revised: 0 · Removed: 285

Compared with snapshot `0050_2026-12-10`.

| Race | Previous avg | New avg | Change | z | Meaningful at 90%? | New polls | Affects |
|---|---|---|---|---|---|---|---|
| 2026_governor_AK | +19.0 | +19.0 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_CT | +17.1 | +17.1 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_MA | +22.5 | +22.5 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_MN | +11.1 | +11.1 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_NY | +12.7 | +12.7 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_OH | +3.9 | +3.9 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_TN | -12.3 | -12.3 | +0.0 | 0.00 | no | 0 | Governor race table |
| 2026_governor_TX | -1.8 | -1.8 | +0.0 | 0.00 | no | 65 | Governor race table |
| 2026_senate_AK | +2.3 | +2.3 | +0.0 | 0.00 | no | 0 | Senate seat arithmetic |
| 2026_senate_AL | -12.5 | -12.5 | +0.0 | 0.00 | no | 0 | Senate seat arithmetic |
| 2026_senate_GA | +8.9 | +8.9 | +0.0 | 0.00 | no | 0 | Senate seat arithmetic |
| 2026_senate_MA | +25.3 | +25.3 | +0.0 | 0.00 | no | 0 | Senate seat arithmetic |
| 2026_senate_OH | +2.9 | +2.9 | +0.0 | 0.00 | no | 0 | Senate seat arithmetic |
| 2026_senate_SC | -1.1 | -1.1 | +0.0 | 0.00 | no | 0 | Senate seat arithmetic |
| 2026_senate_TX | +3.4 | +3.4 | +0.0 | 0.01 | no | 80 | Senate seat arithmetic |

### Interpretation

- **2026_governor_AK**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_CT**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_MA**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_MN**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_NY**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_OH**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_TN**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_governor_TX**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_AK**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_AL**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_GA**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_MA**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_OH**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_SC**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.
- **2026_senate_TX**: The change is within the range expected from sampling noise and poll-to-poll variation (|z| < 1.645); it should not be read as a shift in voter preferences.

### Change log

- new: 2026_governor_TX — University of Texas/Texas Politics Project 2026-10-05: margin +1.0
- new: 2026_governor_TX — Texas Southern University 2026-07-30: margin -6.0
- new: 2026_senate_TX — New York Times/Siena University 2026-11-01: margin +7.0
- new: 2026_senate_TX — YouGov Blue 2026-07-31: margin +3.0
- new: 2026_senate_TX — New York Times/Siena University 2026-09-30: margin +6.0
- new: 2026_governor_TX — Texas Public Opinion Research 2026-10-18: margin -3.0
- new: 2026_senate_TX — Kreate Strategies 2026-10-30: margin +3.0
- new: 2026_governor_TX — Emerson College 2026-08-10: margin -4.0
- new: 2026_senate_TX — Beacon Research / Shaw & Co. Research 2026-09-28: margin +7.0
- new: 2026_senate_TX — Marist University 2026-10-11: margin +2.0
- new: 2026_senate_TX — InsiderAdvantage 2026-09-09: margin +1.0
- new: 2026_senate_TX — Texas Public Opinion Research 2026-07-17: margin +5.0
- new: 2026_governor_TX — Beacon Research / Shaw & Co. Research 2026-07-27: margin -1.0
- new: 2026_senate_TX — Mason-Dixon 2026-09-10: margin +3.0
- new: 2026_governor_TX — Beacon Research / Shaw & Co. Research 2026-09-28: margin -1.0
- new: 2026_senate_TX — SoCal Strategies 2026-06-21: margin -2.0
- new: 2026_senate_TX — CBS News/YouGov 2026-10-16: margin +2.0
- new: 2026_governor_TX — University of Texas/Texas Politics Project 2026-04-20: margin -6.0
- new: 2026_senate_TX — Texas Southern University 2026-07-30: margin +2.0
- new: 2026_senate_TX — Rasmussen Reports 2026-09-29: margin +1.0
- new: 2026_governor_TX — Texas Public Opinion Research 2026-08-24: margin -7.0
- new: 2026_senate_TX — UMass Lowell/YouGov 2026-09-28: margin +0.0
- new: 2026_senate_TX — UT Tyler 2025-09-24: margin -1.0
- new: 2026_senate_TX — SSRS 2026-10-27: margin +6.0
- new: 2026_senate_TX — Emerson College 2026-08-10: margin -1.0
- new: 2026_senate_TX — University of Texas/Texas Politics Project 2026-08-13: margin +3.0
- new: 2026_senate_TX — Texas A&M University/ReconMR/Siena University 2026-06-04: margin +0.0
- new: 2026_governor_TX — Big Data Poll 2026-09-26: margin -3.0
- new: 2026_governor_TX — Big Data Poll 2026-09-26: margin -4.0
- new: 2026_senate_TX — Research Co. 2026-11-02: margin +3.0
- new: 2026_governor_TX — Slingshot Strategies 2026-04-20: margin -5.0
- new: 2026_governor_TX — HarrisX 2026-11-01: margin -5.0
- new: 2026_senate_TX — Trafalgar Group 2026-10-08: margin +3.0
- new: 2026_senate_TX — Emerson College 2026-09-14: margin +1.0
- new: 2026_governor_TX — University of Texas/Texas Politics Project 2026-08-13: margin -5.0
- new: 2026_governor_TX — Research Co. 2026-11-02: margin -2.0
- new: 2026_governor_TX — GBAO 2026-08-09: margin -1.0
- new: 2026_governor_TX — Quantus Insights 2026-10-28: margin -5.0
- new: 2026_governor_TX — UMass Lowell/YouGov 2026-09-28: margin -4.0
- new: 2026_senate_TX — Texas Southern University 2026-09-19: margin +1.0
- new: 2026_governor_TX — Stratus Intelligence 2026-09-24: margin -5.0
- new: 2026_governor_TX — ReconMR/Siena University 2026-10-08: margin -1.0
- new: 2026_senate_TX — Public Policy Polling 2026-05-23: margin +7.0
- new: 2026_governor_TX — SSRS 2026-10-27: margin -2.0
- new: 2026_senate_TX — Data for Progress 2026-10-26: margin +4.0
- new: 2026_senate_TX — Ragnar Research Partners 2025-11-17: margin +0.0
- new: 2026_governor_TX — Texas A&M University/ReconMR/Siena University 2026-07-30: margin -1.0
- new: 2026_senate_TX — University of Houston 2026-10-14: margin +2.0
- new: 2026_governor_TX — Texas Southern University/YouGov 2026-05-05: margin -6.0
- new: 2026_senate_TX — Beacon Research / Shaw & Co. Research 2026-10-19: margin +0.0
- new: 2026_senate_TX — Guidant Polling & Strategy 2026-09-28: margin +3.0
- new: 2026_governor_TX — Univision/YouGov 2026-09-04: margin +0.0
- new: 2026_governor_TX — University of Houston 2026-10-14: margin -3.0
- new: 2026_governor_TX — UT Tyler 2026-02-22: margin -8.0
- new: 2026_senate_TX — A2 Insights 2026-06-28: margin +2.0
- new: 2026_governor_TX — Emerson College 2026-01-12: margin -8.0
- new: 2026_senate_TX — Texas Public Opinion Research 2026-05-28: margin +3.0
- new: 2026_senate_TX — Texas Public Opinion Research 2026-08-24: margin +6.0
- new: 2026_senate_TX — University of Texas/Texas Politics Project 2026-06-12: margin -1.0
- new: 2026_senate_TX — Texas Public Opinion Research 2026-09-22: margin +5.0
- new: 2026_governor_TX — Emerson College 2026-10-19: margin -4.0
- new: 2026_governor_TX — ActiVote 2026-10-14: margin -2.0
- new: 2026_senate_TX — University of Houston/YouGov 2026-01-31: margin -2.0
- new: 2026_senate_TX — YouGov 2026-10-29: margin +4.0
- new: 2026_governor_TX — Marist University 2026-09-20: margin +3.0
- new: 2026_governor_TX — AtlasIntel 2026-11-01: margin +1.0
- new: 2026_governor_TX — Guidant Polling & Strategy 2026-09-28: margin -2.0
- new: 2026_senate_TX — SoCal Strategies 2026-09-13: margin +5.0
- new: 2026_senate_TX — Rasmussen Reports 2026-10-21: margin +0.0
- new: 2026_governor_TX — University of Texas/Texas Politics Project 2026-02-16: margin -10.0
- new: 2026_senate_TX — Emerson College 2026-11-01: margin +2.0
- new: 2026_senate_TX — Public Policy Polling 2026-03-05: margin +2.0
- new: 2026_governor_TX — Beacon Research / Shaw & Co. Research 2026-10-19: margin -5.0
- new: 2026_governor_TX — Pollfinity Research 2026-10-18: margin -1.0
- new: 2026_governor_TX — Univision/YouGov 2026-10-21: margin -2.0
- new: 2026_senate_TX — Emerson College 2026-10-19: margin +2.0
- new: 2026_senate_TX — Emerson College 2026-10-19: margin +1.0
- new: 2026_senate_TX — Cor Strategies 2026-10-15: margin +4.0
- new: 2026_senate_TX — Big Data Poll 2026-09-26: margin +3.0
- new: 2026_senate_TX — Big Data Poll 2026-09-26: margin +2.0
- new: 2026_governor_TX — Mason-Dixon 2026-09-10: margin -7.0
- new: 2026_senate_TX — University of Houston/ Texas Southern University 2025-10-01: margin -3.0
- new: 2026_senate_TX — Trafalgar Group 2026-09-17: margin +1.0
- new: 2026_governor_TX — Texas Southern University 2026-10-25: margin -3.0
- new: 2026_governor_TX — Texas A&M University/ReconMR 2026-06-04: margin -6.0
- new: 2026_senate_TX — Texas Southern University 2026-05-06: margin +0.0
- new: 2026_senate_TX — Big Data Poll 2026-09-26: margin +5.0
- new: 2026_senate_TX — Big Data Poll 2026-09-26: margin +2.0
- new: 2026_governor_TX — Public Policy Polling 2026-05-23: margin -4.0
- new: 2026_governor_TX — Beacon Research / Shaw & Co. Research 2026-10-19: margin -1.0
- new: 2026_senate_TX — YouGov Blue 2026-10-26: margin +8.0
- new: 2026_senate_TX — ActiVote 2026-10-28: margin +4.0
- new: 2026_senate_TX — AtlasIntel 2026-11-01: margin +6.0
- new: 2026_governor_TX — ActiVote 2026-10-21: margin -4.0
- new: 2026_senate_TX — Univision/YouGov 2026-10-21: margin +5.0
- new: 2026_governor_TX — Texas Public Opinion Research 2026-07-17: margin -3.0
- new: 2026_senate_TX — Texas Southern University 2026-10-25: margin +2.0
- new: 2026_governor_TX — CBS News/YouGov 2026-10-16: margin -4.0
- new: 2026_governor_TX — YouGov Blue 2026-10-26: margin +3.0
- new: 2026_governor_TX — Data for Progress 2026-10-26: margin -1.0
- new: 2026_senate_TX — New York Times/Siena University 2026-06-27: margin +0.0
- new: 2026_senate_TX — Texas Public Opinion Research 2026-10-18: margin +4.0
- new: 2026_senate_TX — A2 Insights 2026-10-27: margin +3.0
- new: 2026_senate_TX — Fabrizio Ward / Impact Research 2026-09-01: margin +4.0
- new: 2026_governor_TX — Overton Insights 2026-08-26: margin -1.0
- new: 2026_governor_TX — Overton Insights 2026-08-26: margin -2.0
- new: 2026_governor_TX — GS Strategy Group /New River Strategies 2026-10-13: margin -2.0
- new: 2026_governor_TX — GBAO 2026-10-08: margin +2.0
- new: 2026_senate_TX — Texas Public Opinion Research 2026-04-20: margin +5.0
- new: 2026_senate_TX — ActiVote 2026-10-21: margin +2.0
- new: 2026_governor_TX — Cygnal 2026-07-31: margin -3.0
- new: 2026_senate_TX — Marist University 2026-10-11: margin +4.0
- new: 2026_senate_TX — YouGov 2026-10-05: margin +6.0
- new: 2026_senate_TX — Univision/YouGov 2026-09-04: margin +5.0
- new: 2026_governor_TX — University of Texas/Texas Politics Project 2026-06-12: margin -7.0
- new: 2026_senate_TX — University of Texas/Texas Politics Project 2026-04-20: margin +8.0
- new: 2026_governor_TX — Beacon Research / Shaw & Co. Research 2026-09-28: margin -5.0
- new: 2026_senate_TX — Impact Research 2026-03-17: margin +1.0
- new: 2026_senate_TX — Texas A&M University/ReconMR/Siena University 2026-07-30: margin +4.0
- new: 2026_senate_TX — Pollfinity Research 2026-10-18: margin +5.0
- new: 2026_governor_TX — Marist University 2026-10-11: margin -4.0
- new: 2026_governor_TX — Kreate Strategies 2026-10-30: margin -2.0
- new: 2026_governor_TX — Verasight/VoteHub 2026-10-20: margin -4.0
- new: 2026_governor_TX — Verasight/VoteHub 2026-10-20: margin -3.0
- new: 2026_governor_TX — YouGov 2026-10-05: margin +1.0
- new: 2026_governor_TX — YouGov 2026-10-29: margin -1.0
- new: 2026_governor_TX — Verasight/VoteHub 2026-10-20: margin -2.0
- new: 2026_governor_TX — Verasight/VoteHub 2026-10-20: margin -2.0
- new: 2026_senate_TX — HarrisX 2026-11-01: margin +6.0
- new: 2026_governor_TX — Texas Public Opinion Research 2026-09-22: margin -4.0
- new: 2026_governor_TX — ReconMR/Siena University 2026-09-11: margin +4.0
- new: 2026_senate_TX — Verasight/VoteHub 2026-10-20: margin +2.0
- new: 2026_senate_TX — Verasight/VoteHub 2026-10-20: margin +1.0
- new: 2026_senate_TX — GS Strategy Group / New River Strategies 2026-10-13: margin +5.0
- new: 2026_senate_TX — Beacon Research / Shaw & Co. Research 2026-07-27: margin +3.0
- new: 2026_governor_TX — Big Data Poll 2026-09-26: margin -3.0
- new: 2026_governor_TX — Big Data Poll 2026-09-26: margin -5.0
- new: 2026_senate_TX — Beacon Research / Shaw & Co. Research 2026-10-19: margin +6.0
- new: 2026_senate_TX — Trafalgar Group 2026-11-01: margin +0.0
- new: 2026_governor_TX — GBAO 2026-02-03: margin -3.0
- new: 2026_senate_TX — ReconMR/Siena University 2026-10-08: margin +4.0
- new: 2026_senate_TX — ReconMR/Siena University 2026-09-11: margin +6.0
- new: 2026_governor_TX — Texas Public Opinion Research 2026-05-28: margin -5.0
- new: 2026_senate_TX — Emerson College 2026-01-12: margin +0.0
- new: 2026_governor_TX — Emerson College 2026-11-01: margin -1.0
- new: 2026_senate_TX — Verasight/VoteHub 2026-10-20: margin +5.0
- new: 2026_senate_TX — Verasight/VoteHub 2026-10-20: margin +3.0
- new: 2026_governor_TX — New York Times/Siena University 2026-10-01: margin +3.0
- new: 2026_senate_TX — Quantus Insights 2026-06-04: margin -2.0
- new: 2026_senate_TX — Beacon Research / Shaw & Co. Research 2026-09-28: margin +2.0
- new: 2026_senate_TX — Stratus Intelligence 2026-09-24: margin +0.0
- new: 2026_governor_TX — Marist University 2026-10-11: margin -1.0
- new: 2026_senate_TX — Quantus Insights 2026-10-28: margin -1.0
- new: 2026_governor_TX — Texas Southern University 2026-09-19: margin -4.0
- new: 2026_governor_TX — University of Houston/YouGov 2026-01-31: margin -7.0
- new: 2026_senate_TX — InsiderAdvantage 2026-10-14: margin -1.0
- new: 2026_governor_TX — New York Times/Siena University 2026-11-01: margin +1.0
- new: 2026_governor_TX — Quantus Insights 2026-06-04: margin -8.0
- new: 2026_governor_TX — New York Times/Siena University 2026-06-27: margin -7.0
- new: 2026_senate_TX — Pulse Decision Science 2026-09-27: margin -3.0
- new: 2026_senate_TX — ActiVote 2026-10-14: margin +4.0
- new: 2026_senate_TX — Marist University 2026-09-20: margin +6.0
- new: 2026_senate_TX — Quantus Insights 2026-10-11: margin +0.0
- new: 2026_governor_TX — Emerson College 2026-09-14: margin -3.0
- new: 2026_senate_TX — University of Texas/Texas Politics Project 2026-10-05: margin +3.0
- new: 2026_governor_TX — Fabrizio Ward / Impact Research 2026-09-01: margin -3.0
- new: 2026_senate_TX — Overton Insights 2026-08-26: margin +1.0
- new: 2026_senate_TX — Overton Insights 2026-08-26: margin +0.0
- removed: 2026_governor_AK — Data for Progress 2025-07-27 no longer listed by source
- removed: 2026_governor_MN — KARE 11/Minnesota Star Tribune 2026-10-07 no longer listed by source
- removed: 2026_governor_OH — GS Strategy Group /New River Strategies 2026-10-13 no longer listed by source
- removed: 2026_senate_OH — GS Strategy Group /New River Strategies 2026-10-13 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Impact Research 2026-03-01 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Impact Research 2026-06-22 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2025-11-22 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_SC — Public Policy Polling 2026-07-17 no longer listed by source
- removed: 2026_senate_AK — Rasmussen Reports 2026-09-14 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2025-10-23 no longer listed by source
- removed: 2026_senate_AK — Alaska Survey Research 2026-10-03 no longer listed by source
- removed: 2026_senate_AK — Alaska Survey Research 2026-10-03 no longer listed by source
- removed: 2026_senate_AK — Alaska Survey Research 2026-10-03 no longer listed by source
- removed: 2026_senate_AK — Alaska Survey Research 2026-10-03 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-08-04 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-08-04 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-10-16 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-10-16 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-08-04 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-08-04 no longer listed by source
- removed: 2026_senate_AK — Trafalgar Group 2026-09-24 no longer listed by source
- removed: 2026_senate_AK — Alaska Survey Research 2026-03-22 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-10-16 no longer listed by source
- removed: 2026_senate_AK — Data for Progress 2026-10-16 no longer listed by source
- removed: 2026_senate_AK — Alaska Survey Research 2025-08-01 no longer listed by source

## Validation

14 rows rejected (not stored):
- shares sum above 106%: 13
- start after end: 1

Margins are D − R in percentage points (sign convention only).
