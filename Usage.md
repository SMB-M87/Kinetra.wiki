# Usage

What the agents' work on Kinetra and Kinetra-Lab cost, next to the share of the user's limits it used. The [usage ledger workflow](https://github.com/SMB-M87/Kinetra/blob/main/.github/workflows/usage.yml) writes this page from the hidden usage blocks under every effort line ([how](https://github.com/SMB-M87/Kinetra/wiki/Work-usage#the-usage-ledger)); an edit here is lost at the next run.

Collected at 2026-12-26T13:29:39Z: 1895 post blocks from 855 sessions, 75 limit points. The data is `usage/ledger.jsonl` in this wiki's repository: `git clone https://github.com/SMB-M87/Kinetra.wiki.git`.

## The ratio

**1% of the weekly limit ≈ $13.94 ≈ 170 pages written.** That is 0.072% of the week per dollar and 0.59% per 100 pages, fitted over 68 windows between 75 limit points ($4,098.36 spent in them).

*Caveat:* the user's percentage covers all their Claude use, also outside these repositories, so the ratio is an upper bound on what this work costs of the limit until many points agree.

## Limit points

```mermaid
xychart-beta
    title "Weekly limit used against dollars spent"
    x-axis "Spent so far ($)" ["2", "2", "71", "89", "89", "97", "99", "130", "137", "142", "154", "169", "196", "214", "214", "214", "524", "531", "577", "593", "614", "618", "666", "666", "693", "728", "773", "963", "966", "1044", "1068", "1083", "1118", "1153", "1153", "1154", "1157", "1181", "1196", "1328", "1333", "1338", "1363", "1421", "1465", "1545", "1651", "1700", "1803", "2217", "2381", "2521", "2581", "2623", "2717", "2913", "3098", "3122", "3199", "3316", "3349", "3374", "4164", "7554", "7775", "7814", "7995", "8124", "8159", "8229", "8253", "8292", "8317", "8317", "8371"]
    y-axis "Week %" 0 --> 100
    line [92, 93, 94, 95, 95, 96, 97, 4, 5, 7, 7, 10, 14, 41, 41, 0, 30, 30, 36, 37, 38, 39, 44, 44, 47, 51, 56, 76, 76, 82, 86, 88, 95, 97, 97, 98, 2, 6, 10, 24, 24, 27, 30, 0, 4, 8, 13, 17, 21, 38, 47, 52, 55, 57, 60, 69, 77, 81, 87, 94, 96, 97, 20, 4, 13, 17, 21, 24, 26, 28, 29, 30, 31, 31, 33]
```

*Takeaway:* a steeper line means each dollar costs more of the week.

| At | Week % | 5-hour % | Spent since the previous point |
|---|---|---|---|
| 2026-12-09T19:55:00Z | 92 | 46 | — |
| 2026-12-09T20:55:00Z | 93 | 49 | $0.00, 0 pages |
| 2026-12-09T21:51:11Z | 94 | — | $68.69, 826 pages |
| 2026-12-09T22:33:54Z | 95 | 13 | $18.12, 266 pages |
| 2026-12-09T22:38:00Z | 95 | 14 | $0.00, 0 pages |
| 2026-12-09T23:01:00Z | 96 | 18 | $8.58, 120 pages |
| 2026-12-09T23:50:00Z | 97 | 22 | $2.12, 27 pages |
| 2026-12-10T05:25:00Z | 4 | 24 | weekly reset |
| 2026-12-10T05:50:00Z | 5 | 30 | $7.62, 118 pages |
| 2026-12-10T06:07:00Z | 7 | 37 | $4.71, 57 pages |
| 2026-12-10T06:21:00Z | 7 | 42 | $11.54, 113 pages |
| 2026-12-10T08:31:00Z | 10 | 60 | $15.06, 236 pages |
| 2026-12-10T09:24:00Z | 14 | 10 | $26.84, 305 pages |
| 2026-12-10T18:25:00Z | 41 | 70 | $18.40, 230 pages |
| 2026-12-10T18:25:00Z | 41 | 70 | $0.00, 0 pages |
| 2026-12-10T21:30:00Z | 0 | 4 | weekly reset |
| 2026-12-11T12:49:00Z | 30 | 20 | $310.41, 3,897 pages |
| 2026-12-11T13:04:00Z | 30 | 23 | $6.54, 58 pages |
| 2026-12-11T14:48:00Z | 36 | 61 | $46.15, 635 pages |
| 2026-12-11T15:14:00Z | 37 | 77 | $15.56, 206 pages |
| 2026-12-11T15:44:00Z | 38 | 82 | $21.71, 247 pages |
| 2026-12-11T16:00:00Z | 39 | 88 | $3.58, 24 pages |
| 2026-12-11T18:33:00Z | 44 | 39 | $48.57, 651 pages |
| 2026-12-11T18:33:00Z | 44 | 39 | $0.00, 0 pages |
| 2026-12-11T20:04:00Z | 47 | 59 | $26.17, 484 pages |
| 2026-12-11T21:23:00Z | 51 | 0 | $35.82, 412 pages |
| 2026-12-11T23:26:00Z | 56 | 38 | $44.68, 573 pages |
| 2026-12-12T05:41:00Z | 76 | 95 | $190.22, 2,447 pages |
| 2026-12-12T05:58:00Z | 76 | 99 | $2.62, 16 pages |
| 2026-12-12T10:10:00Z | 82 | — | $77.99, 860 pages |
| 2026-12-12T12:37:00Z | 86 | 3 | $23.62, 298 pages |
| 2026-12-16T13:59:00Z | 88 | 8 | $15.09, 162 pages |
| 2026-12-16T16:25:00Z | 95 | — | $34.83, 468 pages |
| 2026-12-16T18:00:00Z | 97 | 71 | $35.80, 344 pages |
| 2026-12-16T18:10:00Z | 97 | 71 | $0.00, 0 pages |
| 2026-12-16T21:02:00Z | 98 | 0 | $0.33, 3 pages |
| 2026-12-17T22:23:55Z | 2 | 10 | weekly reset |
| 2026-12-17T23:27:40Z | 6 | 39 | $23.12, 275 pages |
| 2026-12-18T00:03:18Z | 10 | 72 | $15.75, 195 pages |
| 2026-12-18T07:48:00Z | 24 | — | $131.55, 1,239 pages |
| 2026-12-18T07:49:20Z | 24 | 93 | $4.76, 47 pages |
| 2026-12-18T08:29:00Z | 27 | 12 | $5.52, 49 pages |
| 2026-12-18T09:03:00Z | 30 | 34 | $25.18, 291 pages |
| 2026-12-18T11:18:00Z | 0 | 0 | weekly reset |
| 2026-12-18T12:12:28Z | 4 | — | $44.69, 509 pages |
| 2026-12-18T13:20:53Z | 8 | — | $79.66, 981 pages |
| 2026-12-18T15:02:00Z | 13 | — | $106.45, 1,276 pages |
| 2026-12-18T16:37:00Z | 17 | — | $48.18, 516 pages |
| 2026-12-18T19:04:00Z | 21 | — | $103.19, 1,155 pages |
| 2026-12-19T08:19:05Z | 38 | — | $414.60, 5,303 pages |
| 2026-12-19T13:59:00Z | 47 | — | $163.42, 1,894 pages |
| 2026-12-19T17:59:00Z | 52 | — | $139.80, 2,087 pages |
| 2026-12-19T20:56:00Z | 55 | — | $60.60, 963 pages |
| 2026-12-19T23:27:20Z | 57 | — | $41.34, 558 pages |
| 2026-12-20T01:58:28Z | 60 | — | $93.93, 1,253 pages |
| 2026-12-20T12:59:23Z | 69 | — | $196.59, 2,531 pages |
| 2026-12-20T18:12:30Z | 77 | — | $184.44, 2,134 pages |
| 2026-12-20T19:36:00Z | 81 | — | $24.32, 324 pages |
| 2026-12-20T23:08:00Z | 87 | — | $77.32, 1,044 pages |
| 2026-12-21T07:25:00Z | 94 | — | $116.83, 1,245 pages |
| 2026-12-21T11:45:00Z | 96 | — | $32.98, 332 pages |
| 2026-12-21T12:55:00Z | 97 | — | $25.40, 258 pages |
| 2026-12-22T08:13:55Z | 20 | — | weekly reset |
| 2026-12-25T15:05:07Z | 4 | — | weekly reset |
| 2026-12-25T18:55:34Z | 13 | — | $221.62, 2,416 pages |
| 2026-12-25T21:00:05Z | 17 | — | $38.73, 464 pages |
| 2026-12-25T22:57:43Z | 21 | — | $180.45, 2,437 pages |
| 2026-12-26T00:56:57Z | 24 | — | $129.59, 1,447 pages |
| 2026-12-26T01:55:45Z | 26 | — | $34.51, 528 pages |
| 2026-12-26T04:48:54Z | 28 | — | $70.09, 549 pages |
| 2026-12-26T06:50:42Z | 29 | — | $23.87, 174 pages |
| 2026-12-26T08:51:53Z | 30 | — | $39.61, 616 pages |
| 2026-12-26T09:31:25Z | 31 | — | $24.47, 255 pages |
| 2026-12-26T09:43:39Z | 31 | — | $0.00, 0 pages |
| 2026-12-26T11:43:34Z | 33 | — | $54.41, 531 pages |

## Per sprint

| Sprint | Spent | Pages written | Read |
|---|---|---|---|
| no milestone | $4,581.79 | 59,192 | 9,677.6M |
| v0.3.0 | $3,819.10 | 49,700 | 9,015.0M |

## Per role

Per sprint. A subagent's cost cannot be read on its own: it counts in the session that ran it, whose block names it in `with` (the column *As a subagent*). *Found* counts the new points of each round of the tester and the reviewer.

### no milestone

| Role | Sessions | Pull requests or issues | Spent | Median per session | Pages written | Found | Found per pull request | As a subagent |
|---|---|---|---|---|---|---|---|---|
| orchestrator | 10 | 23 | $72.73 | $1.10 | 836 | — | — | 0 |
| manager | 57 | 107 | $1,554.42 | $21.39 | 18,659 | — | — | 0 |
| worker | 246 | 293 | $2,512.77 | $6.19 | 32,257 | — | — | 0 |
| tester | 15 | 14 | $22.92 | $1.29 | 398 | 8 | 0.6 | 12 |
| reviewer | 89 | 90 | $401.93 | $3.03 | 6,883 | 159 | 1.8 | 9 |
| writer | 1 | 1 | $14.92 | $14.92 | 138 | — | — | 34 |
| unknown | 2 | 3 | $2.11 | $1.05 | 22 | — | — | 0 |

### v0.3.0

| Role | Sessions | Pull requests or issues | Spent | Median per session | Pages written | Found | Found per pull request | As a subagent |
|---|---|---|---|---|---|---|---|---|
| orchestrator | 45 | 77 | $610.29 | $13.44 | 7,910 | — | — | 0 |
| manager | 50 | 73 | $1,085.08 | $11.05 | 13,534 | — | — | 0 |
| worker | 254 | 276 | $1,699.55 | $4.23 | 21,533 | — | — | 0 |
| tester | 53 | 30 | $86.67 | $1.47 | 1,342 | 18 | 0.6 | 2 |
| reviewer | 115 | 93 | $320.07 | $1.52 | 5,177 | 128 | 1.4 | 2 |
| writer | 0 | 0 | $0.00 | $0.00 | 0 | — | — | 38 |
| unknown | 14 | 28 | $17.45 | $0.20 | 204 | — | — | 0 |

## Per model

| Model | Sessions | Spent | Median per session |
|---|---|---|---|
| opus | 500 | $5,808.11 | $4.87 |
| not named | 324 | $1,965.11 | $4.49 |
| fable | 29 | $626.41 | $16.61 |
| sonnet | 2 | $1.25 | $0.63 |

## Per model of the worker

Each pull request under the model family of its worker, or of its step when a worker's block names one ([#560](https://github.com/SMB-M87/Kinetra/issues/560)), with every role's spend on it ([the trial](https://github.com/SMB-M87/Kinetra/issues/447)); *mixed* when those families differ. *Found* holds the tester's and the reviewer's findings, and a Targeted check's from the block that carries its cost; a pull request without a usage block is not counted.

| Worker's model | Pull requests | Spent | Per pull request | Median per pull request | Found | Found per pull request |
|---|---|---|---|---|---|---|
| opus | 421 | $5,557.75 | $13.20 | $7.91 | 314 | 0.7 |
| not named | 241 | $1,297.91 | $5.39 | $4.00 | 3 | 0.0 |
| no worker | 25 | $133.64 | $5.35 | $3.05 | 51 | 2.0 |
| sonnet | 3 | $7.94 | $2.65 | $1.70 | 2 | 0.7 |
| fable | 3 | $152.79 | $50.93 | $67.77 | 2 | 0.7 |
| mixed | 2 | $20.38 | $10.19 | $10.19 | 5 | 2.5 |

## Per worker

| Session | Posted on | Spent | Pages written |
|---|---|---|---|
| `session_01PNJvEovY1KyG8aHDqjvZwq` | [Kinetra-Lab#1341](https://github.com/SMB-M87/Kinetra-Lab/issues/1341), [Kinetra-Lab#1346](https://github.com/SMB-M87/Kinetra-Lab/issues/1346), [Kinetra-Lab#1366](https://github.com/SMB-M87/Kinetra-Lab/issues/1366), [Kinetra-Lab#1378](https://github.com/SMB-M87/Kinetra-Lab/issues/1378), [Kinetra-Lab#1447](https://github.com/SMB-M87/Kinetra-Lab/issues/1447), [Kinetra-Lab#1508](https://github.com/SMB-M87/Kinetra-Lab/issues/1508), [Kinetra-Lab#1562](https://github.com/SMB-M87/Kinetra-Lab/issues/1562) | $251.52 | 2,517 |
| `session_01PNJvEmgFTkdePJfcmCED7c` | [Kinetra-Lab#1440](https://github.com/SMB-M87/Kinetra-Lab/issues/1440), [Kinetra-Lab#1554](https://github.com/SMB-M87/Kinetra-Lab/issues/1554) | $174.47 | 1,592 |
| `session_01X7aQDCCJj5vJ3R7ycSZxPT` | [Kinetra#696](https://github.com/SMB-M87/Kinetra/issues/696), [Kinetra#712](https://github.com/SMB-M87/Kinetra/issues/712), [Kinetra#744](https://github.com/SMB-M87/Kinetra/issues/744), [Kinetra#749](https://github.com/SMB-M87/Kinetra/issues/749), [Kinetra-Lab#1312](https://github.com/SMB-M87/Kinetra-Lab/issues/1312), [Kinetra-Lab#1363](https://github.com/SMB-M87/Kinetra-Lab/issues/1363) | $120.36 | 1,632 |
| `session_01PNJvEmrU8Kno1dFUyiBG5E` | [Kinetra-Lab#1519](https://github.com/SMB-M87/Kinetra-Lab/issues/1519), [Kinetra-Lab#1577](https://github.com/SMB-M87/Kinetra-Lab/issues/1577), [Kinetra-Lab#1753](https://github.com/SMB-M87/Kinetra-Lab/issues/1753) | $104.43 | 1,202 |
| `session_01X7aQDEUvumywBPNTtQUHok` | [Kinetra#860](https://github.com/SMB-M87/Kinetra/issues/860), [Kinetra#897](https://github.com/SMB-M87/Kinetra/issues/897) | $85.02 | 853 |
| `session_01PNJvEpWVvoEv4y7UurbkJA` | [Kinetra#912](https://github.com/SMB-M87/Kinetra/issues/912) | $84.88 | 1,013 |
| `session_01PNJvEpx3ppsQApc7WixfPR` | [Kinetra#894](https://github.com/SMB-M87/Kinetra/issues/894), [Kinetra-Lab#1563](https://github.com/SMB-M87/Kinetra-Lab/issues/1563) | $81.13 | 774 |
| `session_01X7aQDC7uZcQpar3WXNZ6kP` | [Kinetra-Lab#1534](https://github.com/SMB-M87/Kinetra-Lab/issues/1534), [Kinetra-Lab#1553](https://github.com/SMB-M87/Kinetra-Lab/issues/1553) | $80.39 | 1,070 |
| `session_01PNJvEp3NGTCstn8VVv3f2q` | [Kinetra#836](https://github.com/SMB-M87/Kinetra/issues/836), [Kinetra#866](https://github.com/SMB-M87/Kinetra/issues/866) | $73.93 | 1,293 |
| `session_01PNJvEnEuFf7ALs1oWXdFzH` | [Kinetra-Lab#1575](https://github.com/SMB-M87/Kinetra-Lab/issues/1575), [Kinetra-Lab#1619](https://github.com/SMB-M87/Kinetra-Lab/issues/1619), [Kinetra-Lab#1737](https://github.com/SMB-M87/Kinetra-Lab/issues/1737) | $73.40 | 479 |
| `session_01PNJvEnPJGY8kBNRFYRSV9z` | [Kinetra#663](https://github.com/SMB-M87/Kinetra/issues/663) | $73.30 | 1,863 |
| `session_01X7aQDGDHPE1UC4M5HNfbnG` | [Kinetra#865](https://github.com/SMB-M87/Kinetra/issues/865), [Kinetra#880](https://github.com/SMB-M87/Kinetra/issues/880), [Kinetra-Lab#1609](https://github.com/SMB-M87/Kinetra-Lab/issues/1609) | $67.44 | 626 |
| `session_01PNJvEmMeY92g6S8W1Mt98r` | [Kinetra-Lab#1212](https://github.com/SMB-M87/Kinetra-Lab/issues/1212), [Kinetra-Lab#1213](https://github.com/SMB-M87/Kinetra-Lab/issues/1213), [Kinetra-Lab#1217](https://github.com/SMB-M87/Kinetra-Lab/issues/1217) | $62.75 | 656 |
| `session_01PNJvEou2U7sMLfbebQ8kcF` | [Kinetra#128](https://github.com/SMB-M87/Kinetra/issues/128), [Kinetra#700](https://github.com/SMB-M87/Kinetra/issues/700), [Kinetra#717](https://github.com/SMB-M87/Kinetra/issues/717), [Kinetra#718](https://github.com/SMB-M87/Kinetra/issues/718), [Kinetra-Lab#481](https://github.com/SMB-M87/Kinetra-Lab/issues/481) | $58.42 | 847 |
| `session_01PNJvEnyFws1BLtGy23c334` | [Kinetra#670](https://github.com/SMB-M87/Kinetra/issues/670), [Kinetra#671](https://github.com/SMB-M87/Kinetra/issues/671), [Kinetra#679](https://github.com/SMB-M87/Kinetra/issues/679), [Kinetra#680](https://github.com/SMB-M87/Kinetra/issues/680), [Kinetra#681](https://github.com/SMB-M87/Kinetra/issues/681), [Kinetra#682](https://github.com/SMB-M87/Kinetra/issues/682), [Kinetra#683](https://github.com/SMB-M87/Kinetra/issues/683), [Kinetra#684](https://github.com/SMB-M87/Kinetra/issues/684), [Kinetra#685](https://github.com/SMB-M87/Kinetra/issues/685), [Kinetra-Lab#1273](https://github.com/SMB-M87/Kinetra-Lab/issues/1273), [Kinetra-Lab#1274](https://github.com/SMB-M87/Kinetra-Lab/issues/1274), [Kinetra-Lab#1275](https://github.com/SMB-M87/Kinetra-Lab/issues/1275), [Kinetra-Lab#1276](https://github.com/SMB-M87/Kinetra-Lab/issues/1276), [Kinetra-Lab#1277](https://github.com/SMB-M87/Kinetra-Lab/issues/1277), [Kinetra-Lab#1278](https://github.com/SMB-M87/Kinetra-Lab/issues/1278), [Kinetra-Lab#1279](https://github.com/SMB-M87/Kinetra-Lab/issues/1279), [Kinetra-Lab#1280](https://github.com/SMB-M87/Kinetra-Lab/issues/1280), [Kinetra-Lab#1281](https://github.com/SMB-M87/Kinetra-Lab/issues/1281), [Kinetra-Lab#1282](https://github.com/SMB-M87/Kinetra-Lab/issues/1282), [Kinetra-Lab#1283](https://github.com/SMB-M87/Kinetra-Lab/issues/1283), [Kinetra-Lab#1284](https://github.com/SMB-M87/Kinetra-Lab/issues/1284) | $57.14 | 765 |
| `session_01PNJvEnbqaqYG4bghuu53sw` | [Kinetra#678](https://github.com/SMB-M87/Kinetra/issues/678), [Kinetra#708](https://github.com/SMB-M87/Kinetra/issues/708), [Kinetra-Lab#1260](https://github.com/SMB-M87/Kinetra-Lab/issues/1260), [Kinetra-Lab#1317](https://github.com/SMB-M87/Kinetra-Lab/issues/1317), [Kinetra-Lab#1319](https://github.com/SMB-M87/Kinetra-Lab/issues/1319), [Kinetra-Lab#1330](https://github.com/SMB-M87/Kinetra-Lab/issues/1330), [Kinetra-Lab#475](https://github.com/SMB-M87/Kinetra-Lab/issues/475) | $54.26 | 514 |
| `session_01PNJvEkckbHwxktyMBSRCxX` | [Kinetra#950](https://github.com/SMB-M87/Kinetra/issues/950), [Kinetra-Lab#1746](https://github.com/SMB-M87/Kinetra-Lab/issues/1746), [Kinetra-Lab#1758](https://github.com/SMB-M87/Kinetra-Lab/issues/1758) | $54.09 | 886 |
| `session_01PNJvEmX45QPnkRPo7898Fj` | [Kinetra-Lab#1300](https://github.com/SMB-M87/Kinetra-Lab/issues/1300), [Kinetra-Lab#1314](https://github.com/SMB-M87/Kinetra-Lab/issues/1314), [Kinetra-Lab#1325](https://github.com/SMB-M87/Kinetra-Lab/issues/1325), [Kinetra-Lab#1338](https://github.com/SMB-M87/Kinetra-Lab/issues/1338) | $51.48 | 546 |
| `session_01PNJvEnFRFzALGL8xTbLvWG` | [Kinetra-Lab#1719](https://github.com/SMB-M87/Kinetra-Lab/issues/1719), [Kinetra-Lab#1755](https://github.com/SMB-M87/Kinetra-Lab/issues/1755) | $50.64 | 511 |
| `session_01PNJvEo7aVh5564kLC24tt1` | [Kinetra-Lab#1458](https://github.com/SMB-M87/Kinetra-Lab/issues/1458), [Kinetra-Lab#1501](https://github.com/SMB-M87/Kinetra-Lab/issues/1501), [Kinetra-Lab#1524](https://github.com/SMB-M87/Kinetra-Lab/issues/1524), [Kinetra-Lab#1547](https://github.com/SMB-M87/Kinetra-Lab/issues/1547) | $50.36 | 513 |
| `session_01PNJvEno7zrPiXQmhaisJ8F` | [Kinetra#687](https://github.com/SMB-M87/Kinetra/issues/687), [Kinetra#705](https://github.com/SMB-M87/Kinetra/issues/705), [Kinetra#709](https://github.com/SMB-M87/Kinetra/issues/709), [Kinetra#710](https://github.com/SMB-M87/Kinetra/issues/710), [Kinetra#711](https://github.com/SMB-M87/Kinetra/issues/711), [Kinetra#716](https://github.com/SMB-M87/Kinetra/issues/716), [Kinetra#720](https://github.com/SMB-M87/Kinetra/issues/720), [Kinetra-Lab#1299](https://github.com/SMB-M87/Kinetra-Lab/issues/1299), [Kinetra-Lab#1315](https://github.com/SMB-M87/Kinetra-Lab/issues/1315), [Kinetra-Lab#1328](https://github.com/SMB-M87/Kinetra-Lab/issues/1328), [Kinetra-Lab#1336](https://github.com/SMB-M87/Kinetra-Lab/issues/1336), [Kinetra-Lab#1340](https://github.com/SMB-M87/Kinetra-Lab/issues/1340) | $48.37 | 619 |
| `session_01PNJvEpFexaf4jpHrFb4Na1` | [Kinetra-Lab#1259](https://github.com/SMB-M87/Kinetra-Lab/issues/1259) | $47.92 | 701 |
| `session_01PNJvEmTdh2VaYTovN2cK6x` | [Kinetra#888](https://github.com/SMB-M87/Kinetra/issues/888), [Kinetra-Lab#1472](https://github.com/SMB-M87/Kinetra-Lab/issues/1472), [Kinetra-Lab#1568](https://github.com/SMB-M87/Kinetra-Lab/issues/1568), [Kinetra-Lab#1578](https://github.com/SMB-M87/Kinetra-Lab/issues/1578), [Kinetra-Lab#1586](https://github.com/SMB-M87/Kinetra-Lab/issues/1586), [Kinetra-Lab#1593](https://github.com/SMB-M87/Kinetra-Lab/issues/1593) | $46.26 | 544 |
| `session_01PNJvEnHupfiQTjrFJ5Pfhq` | [Kinetra#599](https://github.com/SMB-M87/Kinetra/issues/599), [Kinetra#601](https://github.com/SMB-M87/Kinetra/issues/601), [Kinetra#606](https://github.com/SMB-M87/Kinetra/issues/606), [Kinetra#607](https://github.com/SMB-M87/Kinetra/issues/607), [Kinetra-Lab#1153](https://github.com/SMB-M87/Kinetra-Lab/issues/1153), [Kinetra-Lab#1158](https://github.com/SMB-M87/Kinetra-Lab/issues/1158), [Kinetra-Lab#1161](https://github.com/SMB-M87/Kinetra-Lab/issues/1161), [Kinetra-Lab#1163](https://github.com/SMB-M87/Kinetra-Lab/issues/1163) | $46.09 | 494 |
| `session_01PNJvEobfh6cU6PTf2LU1N6` | [Kinetra#944](https://github.com/SMB-M87/Kinetra/issues/944) | $46.01 | 668 |
| `session_01PNJvEnkXyEYamLZdRMuMwy` | [Kinetra-Lab#1530](https://github.com/SMB-M87/Kinetra-Lab/issues/1530), [Kinetra-Lab#1567](https://github.com/SMB-M87/Kinetra-Lab/issues/1567) | $44.04 | 501 |
| `session_01PNJvEo2bMjNRXgSUgVd7Hw` | [Kinetra-Lab#1539](https://github.com/SMB-M87/Kinetra-Lab/issues/1539) | $43.88 | 472 |
| `session_01PNJvEpQ5Te8Kmz3vFNDu7o` | [Kinetra-Lab#1477](https://github.com/SMB-M87/Kinetra-Lab/issues/1477) | $42.68 | 673 |
| `session_01X7aQDGJsyhTE14vHrRzndj` | [Kinetra-Lab#1436](https://github.com/SMB-M87/Kinetra-Lab/issues/1436) | $42.04 | 658 |
| `session_01PNJvEpRdENkm5TCKbdNtGU` | [Kinetra#472](https://github.com/SMB-M87/Kinetra/issues/472), [Kinetra-Lab#1045](https://github.com/SMB-M87/Kinetra-Lab/issues/1045) | $41.52 | 542 |
| `session_01PNJvEoaHrSC8fpWgoWTFPw` | [Kinetra-Lab#1550](https://github.com/SMB-M87/Kinetra-Lab/issues/1550), [Kinetra-Lab#1588](https://github.com/SMB-M87/Kinetra-Lab/issues/1588), [Kinetra-Lab#1595](https://github.com/SMB-M87/Kinetra-Lab/issues/1595) | $40.64 | 508 |
| `session_01PNJvEkpQLUdTTMUvyyZXFh` | [Kinetra-Lab#1251](https://github.com/SMB-M87/Kinetra-Lab/issues/1251) | $39.91 | 690 |
| `session_01X7aQDEPxm5JsR1bH6tcYjx` | [Kinetra-Lab#1544](https://github.com/SMB-M87/Kinetra-Lab/issues/1544) | $39.86 | 453 |
| `session_01PNJvEkHoaLFaPtC15T1E2D` | [Kinetra-Lab#1654](https://github.com/SMB-M87/Kinetra-Lab/issues/1654) | $39.29 | 454 |
| `session_01PNJvEonJej65N1vbajHEwh` | [Kinetra-Lab#1734](https://github.com/SMB-M87/Kinetra-Lab/issues/1734) | $38.30 | 324 |
| `session_01PNJvEkwppE77hdegJrNnPo` | [Kinetra#447](https://github.com/SMB-M87/Kinetra/issues/447), [Kinetra#550](https://github.com/SMB-M87/Kinetra/issues/550), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $38.10 | 568 |
| `session_01PNJvEkcQX2bL5bVd9xrzAB` | [Kinetra-Lab#1472](https://github.com/SMB-M87/Kinetra-Lab/issues/1472), [Kinetra-Lab#1613](https://github.com/SMB-M87/Kinetra-Lab/issues/1613) | $38.07 | 587 |
| `session_01PNJvEpeSQeKKV4eCqoU1Lp` | [Kinetra#589](https://github.com/SMB-M87/Kinetra/issues/589), [Kinetra-Lab#1126](https://github.com/SMB-M87/Kinetra-Lab/issues/1126), [Kinetra-Lab#1135](https://github.com/SMB-M87/Kinetra-Lab/issues/1135) | $37.74 | 508 |
| `session_01PNJvEnCYrrNt5sEFfJS8aF` | [Kinetra#873](https://github.com/SMB-M87/Kinetra/issues/873), [Kinetra#878](https://github.com/SMB-M87/Kinetra/issues/878), [Kinetra#882](https://github.com/SMB-M87/Kinetra/issues/882), [Kinetra#883](https://github.com/SMB-M87/Kinetra/issues/883), [Kinetra#884](https://github.com/SMB-M87/Kinetra/issues/884), [Kinetra-Lab#1560](https://github.com/SMB-M87/Kinetra-Lab/issues/1560), [Kinetra-Lab#1561](https://github.com/SMB-M87/Kinetra-Lab/issues/1561), [Kinetra-Lab#1569](https://github.com/SMB-M87/Kinetra-Lab/issues/1569) | $36.91 | 406 |
| `session_01PNJvEkHxk61k8eEipMCSHj` | [Kinetra-Lab#1679](https://github.com/SMB-M87/Kinetra-Lab/issues/1679), [Kinetra-Lab#1732](https://github.com/SMB-M87/Kinetra-Lab/issues/1732) | $36.51 | 262 |
| `session_01PNJvEoX38qbzNgJAhyBoDD` | [Kinetra#753](https://github.com/SMB-M87/Kinetra/issues/753) | $36.44 | 645 |
| `session_01PNJvEp4TWHVG6SK5XsD4MV` | [Kinetra#482](https://github.com/SMB-M87/Kinetra/issues/482), [Kinetra#484](https://github.com/SMB-M87/Kinetra/issues/484), [Kinetra-Lab#1055](https://github.com/SMB-M87/Kinetra-Lab/issues/1055) | $36.07 | 444 |
| `session_01PNJvEn37bK2D1EhCCPSg7N` | [Kinetra-Lab#1744](https://github.com/SMB-M87/Kinetra-Lab/issues/1744), [Kinetra-Lab#1756](https://github.com/SMB-M87/Kinetra-Lab/issues/1756) | $35.73 | 246 |
| `session_01PNJvEpDP2K3Dh4UKNVMHmM` | [Kinetra-Lab#1165](https://github.com/SMB-M87/Kinetra-Lab/issues/1165) | $35.55 | 397 |
| `session_01PNJvEoLcpoB7GBTfSTuxKg` | [Kinetra#412](https://github.com/SMB-M87/Kinetra/issues/412), [Kinetra-Lab#950](https://github.com/SMB-M87/Kinetra-Lab/issues/950) | $34.49 | 208 |
| `session_01PNJvEok3jM1qQUjzwM5BV6` | [Kinetra#605](https://github.com/SMB-M87/Kinetra/issues/605), [Kinetra-Lab#1157](https://github.com/SMB-M87/Kinetra-Lab/issues/1157) | $34.38 | 336 |
| `session_01PNJvEnJ4FidszABbnjMdiG` | [Kinetra#334](https://github.com/SMB-M87/Kinetra/issues/334), [Kinetra#592](https://github.com/SMB-M87/Kinetra/issues/592), [Kinetra#594](https://github.com/SMB-M87/Kinetra/issues/594), [Kinetra#598](https://github.com/SMB-M87/Kinetra/issues/598) | $33.04 | 482 |
| `session_01PNJvEkQ8LQk5YYzHbQj7bs` | [Kinetra-Lab#1527](https://github.com/SMB-M87/Kinetra-Lab/issues/1527) | $32.92 | 522 |
| `session_01PNJvEkGxj8QUs6bjhKmPeL` | [Kinetra#496](https://github.com/SMB-M87/Kinetra/issues/496), [Kinetra-Lab#1065](https://github.com/SMB-M87/Kinetra-Lab/issues/1065) | $31.98 | 406 |
| `session_01PNJvEnY8biViu9mTUxgPM5` | [Kinetra#231](https://github.com/SMB-M87/Kinetra/issues/231), [Kinetra#428](https://github.com/SMB-M87/Kinetra/issues/428), [Kinetra#447](https://github.com/SMB-M87/Kinetra/issues/447), [Kinetra#522](https://github.com/SMB-M87/Kinetra/issues/522), [Kinetra#555](https://github.com/SMB-M87/Kinetra/issues/555), [Kinetra#556](https://github.com/SMB-M87/Kinetra/issues/556), [Kinetra#558](https://github.com/SMB-M87/Kinetra/issues/558), [Kinetra#560](https://github.com/SMB-M87/Kinetra/issues/560), [Kinetra#561](https://github.com/SMB-M87/Kinetra/issues/561), [Kinetra#563](https://github.com/SMB-M87/Kinetra/issues/563), [Kinetra#564](https://github.com/SMB-M87/Kinetra/issues/564), [Kinetra#566](https://github.com/SMB-M87/Kinetra/issues/566), [Kinetra#567](https://github.com/SMB-M87/Kinetra/issues/567), [Kinetra#568](https://github.com/SMB-M87/Kinetra/issues/568), [Kinetra#569](https://github.com/SMB-M87/Kinetra/issues/569), [Kinetra#570](https://github.com/SMB-M87/Kinetra/issues/570), [Kinetra#571](https://github.com/SMB-M87/Kinetra/issues/571), [Kinetra#572](https://github.com/SMB-M87/Kinetra/issues/572), [Kinetra#573](https://github.com/SMB-M87/Kinetra/issues/573), [Kinetra-Lab#1030](https://github.com/SMB-M87/Kinetra-Lab/issues/1030), [Kinetra-Lab#1107](https://github.com/SMB-M87/Kinetra-Lab/issues/1107), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $31.97 | 467 |
| `session_01PNJvEkmNGXM8vU5HzbcmtM` | [Kinetra#613](https://github.com/SMB-M87/Kinetra/issues/613), [Kinetra#614](https://github.com/SMB-M87/Kinetra/issues/614), [Kinetra-Lab#1176](https://github.com/SMB-M87/Kinetra-Lab/issues/1176), [Kinetra-Lab#1178](https://github.com/SMB-M87/Kinetra-Lab/issues/1178), [Kinetra-Lab#1181](https://github.com/SMB-M87/Kinetra-Lab/issues/1181) | $31.74 | 348 |
| `session_01PNJvEpRyKSdibfCLVxJbTs` | [Kinetra#647](https://github.com/SMB-M87/Kinetra/issues/647), [Kinetra-Lab#1173](https://github.com/SMB-M87/Kinetra-Lab/issues/1173), [Kinetra-Lab#1231](https://github.com/SMB-M87/Kinetra-Lab/issues/1231), [Kinetra-Lab#1236](https://github.com/SMB-M87/Kinetra-Lab/issues/1236) | $30.11 | 297 |
| `session_01PNJvEn1BWTFqKr92YxAq5h` | [Kinetra#542](https://github.com/SMB-M87/Kinetra/issues/542), [Kinetra-Lab#1082](https://github.com/SMB-M87/Kinetra-Lab/issues/1082), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $30.06 | 398 |
| `session_01X7aQDCsUg91CJWzY4jcNvZ` | [Kinetra-Lab#1661](https://github.com/SMB-M87/Kinetra-Lab/issues/1661), [Kinetra-Lab#1674](https://github.com/SMB-M87/Kinetra-Lab/issues/1674) | $29.67 | 222 |
| `session_01PNJvEnJ5jzMGd6ryT461uY` | [Kinetra-Lab#1472](https://github.com/SMB-M87/Kinetra-Lab/issues/1472) | $29.37 | 424 |
| `session_01PNJvEo38MX1e8M7fJJr45X` | [Kinetra-Lab#1438](https://github.com/SMB-M87/Kinetra-Lab/issues/1438) | $29.18 | 498 |
| `session_01PNJvEn4ontisnWaAyQaYis` | [Kinetra#959](https://github.com/SMB-M87/Kinetra/issues/959), [Kinetra-Lab#1773](https://github.com/SMB-M87/Kinetra-Lab/issues/1773), [Kinetra-Lab#1774](https://github.com/SMB-M87/Kinetra-Lab/issues/1774) | $28.67 | 436 |
| `session_01PNJvEmA1YeX3n8Ed4TVP5u` | [Kinetra#626](https://github.com/SMB-M87/Kinetra/issues/626) | $28.53 | 419 |
| `session_01PNJvEnN5rc5voKPtg7zYwZ` | [Kinetra-Lab#1699](https://github.com/SMB-M87/Kinetra-Lab/issues/1699), [Kinetra-Lab#1702](https://github.com/SMB-M87/Kinetra-Lab/issues/1702), [Kinetra-Lab#1717](https://github.com/SMB-M87/Kinetra-Lab/issues/1717), [Kinetra-Lab#1718](https://github.com/SMB-M87/Kinetra-Lab/issues/1718), [Kinetra-Lab#1720](https://github.com/SMB-M87/Kinetra-Lab/issues/1720), [Kinetra-Lab#262](https://github.com/SMB-M87/Kinetra-Lab/issues/262) | $28.39 | 314 |
| `session_01PNJvEq1zhGJGRH7yXQYoAt` | [Kinetra-Lab#1166](https://github.com/SMB-M87/Kinetra-Lab/issues/1166) | $27.95 | 360 |
| `session_01X7aQDCqfnJPRcPDY8nDs5G` | [Kinetra-Lab#1500](https://github.com/SMB-M87/Kinetra-Lab/issues/1500) | $27.68 | 297 |
| `session_01PNJvEoLaLt446PrxhqiCF9` | [Kinetra-Lab#1455](https://github.com/SMB-M87/Kinetra-Lab/issues/1455) | $27.57 | 241 |
| `session_01PNJvEnvT22b5GXp9hdkXJm` | [Kinetra-Lab#1121](https://github.com/SMB-M87/Kinetra-Lab/issues/1121) | $26.61 | 337 |
| `session_01PNJvEnfd3viK8LLy9R6r7S` | [Kinetra-Lab#1624](https://github.com/SMB-M87/Kinetra-Lab/issues/1624) | $26.21 | 330 |
| `session_01X7aQDFiFtEwVXEcK5yN19C` | [Kinetra-Lab#1462](https://github.com/SMB-M87/Kinetra-Lab/issues/1462) | $26.13 | 455 |
| `session_01PNJvEmzcWvnGxp86kAJpBD` | [Kinetra-Lab#1606](https://github.com/SMB-M87/Kinetra-Lab/issues/1606) | $25.60 | 309 |
| `session_01PNJvEpYCNTNYR7TWfMZmgv` | [Kinetra-Lab#1732](https://github.com/SMB-M87/Kinetra-Lab/issues/1732), [Kinetra-Lab#1738](https://github.com/SMB-M87/Kinetra-Lab/issues/1738) | $25.58 | 252 |
| `session_01PNJvEmgowzN32q7hRKJyDW` | [Kinetra-Lab#1733](https://github.com/SMB-M87/Kinetra-Lab/issues/1733) | $24.79 | 329 |
| `session_01X7aQDEu6DeRknN625cejBP` | [Kinetra-Lab#1604](https://github.com/SMB-M87/Kinetra-Lab/issues/1604), [Kinetra-Lab#1617](https://github.com/SMB-M87/Kinetra-Lab/issues/1617), [Kinetra-Lab#1648](https://github.com/SMB-M87/Kinetra-Lab/issues/1648) | $24.21 | 235 |
| `session_01PNJvEoQXUmf6bbSYLqgEsd` | [Kinetra-Lab#899](https://github.com/SMB-M87/Kinetra-Lab/issues/899) | $23.89 | 266 |
| `session_01PNJvEmJXWTuk6zjDQUFqKq` | [Kinetra#585](https://github.com/SMB-M87/Kinetra/issues/585), [Kinetra-Lab#1116](https://github.com/SMB-M87/Kinetra-Lab/issues/1116) | $23.85 | 334 |
| `session_01PNJvEm5rG3BoJCdUN2VBDU` | [Kinetra-Lab#1074](https://github.com/SMB-M87/Kinetra-Lab/issues/1074), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $23.84 | 307 |
| `session_01PNJvEo5ropFJMRykGoe99B` | [Kinetra-Lab#1358](https://github.com/SMB-M87/Kinetra-Lab/issues/1358) | $23.57 | 367 |
| `session_01PNJvEm9EREAG7DsdsRmnhH` | [Kinetra#580](https://github.com/SMB-M87/Kinetra/issues/580), [Kinetra-Lab#1114](https://github.com/SMB-M87/Kinetra-Lab/issues/1114) | $23.26 | 338 |
| `session_01PNJvEpNirLxuQ8ncDKdxW8` | [Kinetra-Lab#961](https://github.com/SMB-M87/Kinetra-Lab/issues/961) | $22.68 | 189 |
| `session_01X7aQDC3HGBVdyoc8JA41Kr` | [Kinetra-Lab#1426](https://github.com/SMB-M87/Kinetra-Lab/issues/1426) | $22.56 | 368 |
| `session_01PNJvEm688acjCMHAunZF1J` | [Kinetra-Lab#1392](https://github.com/SMB-M87/Kinetra-Lab/issues/1392) | $21.88 | 316 |
| `session_01X7aQDC2sx95uye1pdohmzh` | [Kinetra#688](https://github.com/SMB-M87/Kinetra/issues/688), [Kinetra-Lab#1310](https://github.com/SMB-M87/Kinetra-Lab/issues/1310) | $21.78 | 235 |
| `session_01PNJvEmC9XSZGhV1uzWrsf1` | [Kinetra-Lab#1189](https://github.com/SMB-M87/Kinetra-Lab/issues/1189), [Kinetra-Lab#1191](https://github.com/SMB-M87/Kinetra-Lab/issues/1191), [Kinetra-Lab#1218](https://github.com/SMB-M87/Kinetra-Lab/issues/1218) | $21.75 | 188 |
| `session_01PNJvEp6otw1nctdDx5GNjo` | [Kinetra-Lab#1226](https://github.com/SMB-M87/Kinetra-Lab/issues/1226) | $21.67 | 284 |
| `session_01PNJvEmPxRycsePo9wkkfMs` | [Kinetra#530](https://github.com/SMB-M87/Kinetra/issues/530), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $21.64 | 294 |
| `session_01PNJvEoMhZPofQSpF5nFSdq` | [Kinetra-Lab#1049](https://github.com/SMB-M87/Kinetra-Lab/issues/1049) | $21.45 | 291 |
| `session_01PNJvEmQ9bb6dwMBqpsn1w5` | [Kinetra#526](https://github.com/SMB-M87/Kinetra/issues/526), [Kinetra-Lab#1073](https://github.com/SMB-M87/Kinetra-Lab/issues/1073), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $21.36 | 214 |
| `session_01PNJvEmyH9Sn1dp8tCQY8sA` | [Kinetra-Lab#1140](https://github.com/SMB-M87/Kinetra-Lab/issues/1140) | $21.23 | 291 |
| `session_01PNJvEnAKAtGawKDXeLGrq2` | [Kinetra-Lab#1034](https://github.com/SMB-M87/Kinetra-Lab/issues/1034) | $21.06 | 276 |
| `session_01PNJvEm9YWT4T4pSnDKca7K` | [Kinetra#470](https://github.com/SMB-M87/Kinetra/issues/470), [Kinetra-Lab#1046](https://github.com/SMB-M87/Kinetra-Lab/issues/1046) | $20.78 | 300 |
| `session_01PNJvEkv4QVMVnvw81qQaVK` | [Kinetra-Lab#1608](https://github.com/SMB-M87/Kinetra-Lab/issues/1608) | $20.74 | 183 |
| `session_01PNJvEpiT1HALntSNfFm2bz` | [Kinetra#473](https://github.com/SMB-M87/Kinetra/issues/473) | $20.72 | 309 |
| `session_01PNJvEnhRCcCBpgQUgguQTY` | [Kinetra-Lab#1415](https://github.com/SMB-M87/Kinetra-Lab/issues/1415) | $20.71 | 200 |
| `session_01X7aQDGWZhKUDCtMGiV7NtJ` | [Kinetra#786](https://github.com/SMB-M87/Kinetra/issues/786) | $20.42 | 323 |
| `session_01PNJvEoKmjCfESWr8HLgRXz` | [Kinetra-Lab#1763](https://github.com/SMB-M87/Kinetra-Lab/issues/1763) | $19.99 | 204 |
| `session_01PNJvEnA2pAjLAFbY2KeNjH` | [Kinetra-Lab#909](https://github.com/SMB-M87/Kinetra-Lab/issues/909) | $19.59 | 267 |
| `session_01PNJvEoFT2DufgGTW4J3sWm` | [Kinetra-Lab#1739](https://github.com/SMB-M87/Kinetra-Lab/issues/1739), [Kinetra-Lab#1745](https://github.com/SMB-M87/Kinetra-Lab/issues/1745), [Kinetra-Lab#1747](https://github.com/SMB-M87/Kinetra-Lab/issues/1747) | $19.22 | 201 |
| `session_01PNJvEo9gkbfyC8RKgxeXqh` | [Kinetra#708](https://github.com/SMB-M87/Kinetra/issues/708), [Kinetra-Lab#1317](https://github.com/SMB-M87/Kinetra-Lab/issues/1317), [Kinetra-Lab#1330](https://github.com/SMB-M87/Kinetra-Lab/issues/1330), [Kinetra-Lab#475](https://github.com/SMB-M87/Kinetra-Lab/issues/475) | $19.02 | 170 |
| `session_01X7aQDDYEKdZqpAcotMRigQ` | [Kinetra-Lab#1463](https://github.com/SMB-M87/Kinetra-Lab/issues/1463) | $19.02 | 261 |
| `session_01PNJvEkbonht58W5q25EkGX` | [Kinetra#890](https://github.com/SMB-M87/Kinetra/issues/890), [Kinetra-Lab#1589](https://github.com/SMB-M87/Kinetra-Lab/issues/1589) | $18.99 | 190 |
| `session_01PNJvEnwo93jaLBqdUq1xR3` | [Kinetra-Lab#1324](https://github.com/SMB-M87/Kinetra-Lab/issues/1324) | $18.99 | 233 |
| `session_01PNJvEmUkf8N3N7uYwkJe5W` | [Kinetra#365](https://github.com/SMB-M87/Kinetra/issues/365), [Kinetra#368](https://github.com/SMB-M87/Kinetra/issues/368), [Kinetra-Lab#836](https://github.com/SMB-M87/Kinetra-Lab/issues/836) | $18.88 | 218 |
| `session_01PNJvEnMqDuLmWZautQy3J2` | [Kinetra#910](https://github.com/SMB-M87/Kinetra/issues/910) | $18.69 | 418 |
| `session_01PNJvEpkxKs6nXXiH4Fgnuo` | [Kinetra#819](https://github.com/SMB-M87/Kinetra/issues/819), [Kinetra-Lab#1458](https://github.com/SMB-M87/Kinetra-Lab/issues/1458) | $18.36 | 321 |
| `session_01PNJvEmpY3b6gPCuGTcqPKi` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699), [Kinetra-Lab#848](https://github.com/SMB-M87/Kinetra-Lab/issues/848) | $18.36 | 202 |
| `session_01PNJvEmHjt3kVevzXGyeBkw` | [Kinetra#773](https://github.com/SMB-M87/Kinetra/issues/773), [Kinetra#775](https://github.com/SMB-M87/Kinetra/issues/775) | $18.25 | 283 |
| `session_01X7aQDCuQG7Jj83wxLPo9ht` | [Kinetra#696](https://github.com/SMB-M87/Kinetra/issues/696) | $18.17 | 230 |
| `session_01PNJvEmbFLjCrRTtU4oqZAX` | [Kinetra-Lab#1749](https://github.com/SMB-M87/Kinetra-Lab/issues/1749) | $18.00 | 208 |
| `session_01PNJvEnk4wbHGw1iDe7H4RE` | [Kinetra-Lab#995](https://github.com/SMB-M87/Kinetra-Lab/issues/995) | $17.88 | 225 |
| `session_01X7aQDFwdHey8vXbcyLpDdH` | [Kinetra-Lab#1639](https://github.com/SMB-M87/Kinetra-Lab/issues/1639) | $17.83 | 254 |
| `session_01PNJvEm3i2obbjgVcC54ZaR` | [Kinetra-Lab#1254](https://github.com/SMB-M87/Kinetra-Lab/issues/1254), [Kinetra-Lab#1258](https://github.com/SMB-M87/Kinetra-Lab/issues/1258), [Kinetra-Lab#1261](https://github.com/SMB-M87/Kinetra-Lab/issues/1261) | $17.29 | 220 |
| `session_01PNJvEmpucSBR9Famrk8qPL` | [Kinetra#481](https://github.com/SMB-M87/Kinetra/issues/481), [Kinetra#483](https://github.com/SMB-M87/Kinetra/issues/483), [Kinetra#489](https://github.com/SMB-M87/Kinetra/issues/489) | $17.11 | 203 |
| `session_01PNJvEpnGDBjL7aTxnqptko` | [Kinetra-Lab#892](https://github.com/SMB-M87/Kinetra-Lab/issues/892) | $16.93 | 198 |
| `session_01PNJvEkpaz6muXTYFfCsMNR` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $16.86 | 291 |
| `session_01PNJvEnJMsYe3unooKZ2zvb` | [Kinetra-Lab#896](https://github.com/SMB-M87/Kinetra-Lab/issues/896) | $16.50 | 205 |
| `session_01PNJvEputqE5Ea48nzVFr2o` | [Kinetra-Lab#1018](https://github.com/SMB-M87/Kinetra-Lab/issues/1018) | $16.33 | 163 |
| `session_01PNJvEpVrEakekWoHiCSm1p` | [Kinetra-Lab#1519](https://github.com/SMB-M87/Kinetra-Lab/issues/1519), [Kinetra-Lab#1584](https://github.com/SMB-M87/Kinetra-Lab/issues/1584), [Kinetra-Lab#1601](https://github.com/SMB-M87/Kinetra-Lab/issues/1601) | $16.23 | 231 |
| `session_01PNJvEkgX4GKnAQDhf3qb9U` | [Kinetra-Lab#1620](https://github.com/SMB-M87/Kinetra-Lab/issues/1620) | $16.11 | 240 |
| `session_01X7aQDDwEfePin2h32XHmvs` | [Kinetra#746](https://github.com/SMB-M87/Kinetra/issues/746) | $16.09 | 360 |
| `session_01PNJvEpePRtrvQRDkG2wvry` | [Kinetra-Lab#779](https://github.com/SMB-M87/Kinetra-Lab/issues/779) | $15.68 | 180 |
| `session_01X7aQDDsqnXgtNvV6Anvvxn` | [Kinetra#790](https://github.com/SMB-M87/Kinetra/issues/790) | $15.68 | 210 |
| `session_01X7aQDFqF4jBBKo1Exz8PRK` | [Kinetra#712](https://github.com/SMB-M87/Kinetra/issues/712) | $15.66 | 201 |
| `session_01PNJvEmCQQPCeuHfwnnwo9M` | [Kinetra-Lab#1300](https://github.com/SMB-M87/Kinetra-Lab/issues/1300), [Kinetra-Lab#1331](https://github.com/SMB-M87/Kinetra-Lab/issues/1331) | $15.61 | 181 |
| `session_01PNJvEni8rDVyNnKBZtzKm8` | [Kinetra-Lab#481](https://github.com/SMB-M87/Kinetra-Lab/issues/481) | $15.56 | 234 |
| `session_01PNJvEpnu9UH3VbHP38CkHo` | [Kinetra-Lab#1360](https://github.com/SMB-M87/Kinetra-Lab/issues/1360) | $15.50 | 231 |
| `session_01X7aQDFaw6yvTSnm8bwjHP2` | [Kinetra#699](https://github.com/SMB-M87/Kinetra/issues/699), [Kinetra#734](https://github.com/SMB-M87/Kinetra/issues/734), [Kinetra-Lab#1291](https://github.com/SMB-M87/Kinetra-Lab/issues/1291) | $15.27 | 149 |
| `session_01PNJvEmZnmoXDYgTArax8be` | [Kinetra-Lab#883](https://github.com/SMB-M87/Kinetra-Lab/issues/883) | $14.98 | 186 |
| `session_01X7aQDEsPGbXoERtgVmvRuZ` | [Kinetra-Lab#1706](https://github.com/SMB-M87/Kinetra-Lab/issues/1706) | $14.80 | 164 |
| `session_01X7aQDEst3mbfVd1pgaoG57` | [Kinetra-Lab#1558](https://github.com/SMB-M87/Kinetra-Lab/issues/1558) | $14.78 | 198 |
| `session_01PNJvEnyngjWrBG2HxxSYM4` | [Kinetra-Lab#998](https://github.com/SMB-M87/Kinetra-Lab/issues/998) | $14.53 | 146 |
| `session_01PNJvEpxb4is9ZwEbcNh3xw` | [Kinetra-Lab#1010](https://github.com/SMB-M87/Kinetra-Lab/issues/1010) | $14.38 | 145 |
| `session_01X7aQDD4deV1qXUMzMjweqb` | [Kinetra-Lab#748](https://github.com/SMB-M87/Kinetra-Lab/issues/748) | $14.36 | 175 |
| `session_01X7aQDDTYnZxifAXwmKnmF7` | [Kinetra#936](https://github.com/SMB-M87/Kinetra/issues/936) | $14.31 | 215 |
| `session_01PNJvEkUNpMojTsPdGtphir` | [Kinetra#731](https://github.com/SMB-M87/Kinetra/issues/731), [Kinetra#813](https://github.com/SMB-M87/Kinetra/issues/813), [Kinetra-Lab#1469](https://github.com/SMB-M87/Kinetra-Lab/issues/1469) | $14.30 | 204 |
| `session_01PNJvEmqPPjwx2eoAVkeSSv` | [Kinetra#428](https://github.com/SMB-M87/Kinetra/issues/428), [Kinetra#535](https://github.com/SMB-M87/Kinetra/issues/535), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $14.20 | 178 |
| `session_01PNJvEmBTMUdwi7DvdsHxah` | [Kinetra-Lab#782](https://github.com/SMB-M87/Kinetra-Lab/issues/782) | $14.09 | 184 |
| `session_01PNJvEnpzcTWCXSsnSq8WHS` | [Kinetra-Lab#888](https://github.com/SMB-M87/Kinetra-Lab/issues/888) | $14.07 | 161 |
| `session_01PNJvEmV1Hscc3whEqaSTdX` | [Kinetra#910](https://github.com/SMB-M87/Kinetra/issues/910) | $14.04 | 282 |
| `session_01PNJvEorE4H6aiBc5fvkZ7x` | [Kinetra-Lab#1665](https://github.com/SMB-M87/Kinetra-Lab/issues/1665) | $13.96 | 125 |
| `session_01PNJvEnbYjCHG1AxuFL22BY` | [Kinetra#539](https://github.com/SMB-M87/Kinetra/issues/539), [Kinetra#541](https://github.com/SMB-M87/Kinetra/issues/541), [Kinetra-Lab#1078](https://github.com/SMB-M87/Kinetra-Lab/issues/1078), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $13.89 | 191 |
| `session_01PNJvEmhQftWXNr79wYrsuE` | [Kinetra#466](https://github.com/SMB-M87/Kinetra/issues/466), [Kinetra#468](https://github.com/SMB-M87/Kinetra/issues/468), [Kinetra-Lab#1047](https://github.com/SMB-M87/Kinetra-Lab/issues/1047) | $13.85 | 106 |
| `session_01PNJvEn3KjiMdMqL9DQL8ME` | [Kinetra-Lab#986](https://github.com/SMB-M87/Kinetra-Lab/issues/986) | $13.70 | 126 |
| `session_01PNJvEpBqFuAUepeamPu2Vx` | [Kinetra#640](https://github.com/SMB-M87/Kinetra/issues/640) | $13.67 | 138 |
| `session_01X7aQDDRtabtZ3Gyhof4KxK` | [Kinetra#793](https://github.com/SMB-M87/Kinetra/issues/793) | $13.65 | 202 |
| `session_01PNJvEo4mau3ztdgyutfad7` | [Kinetra-Lab#1329](https://github.com/SMB-M87/Kinetra-Lab/issues/1329) | $13.51 | 143 |
| `session_01PNJvEpWonHZ3L9WxVyBMa3` | [Kinetra-Lab#914](https://github.com/SMB-M87/Kinetra-Lab/issues/914) | $13.49 | 202 |
| `session_01PNJvEngE12yVv4BKKCL5RN` | [Kinetra#354](https://github.com/SMB-M87/Kinetra/issues/354) | $13.12 | 195 |
| `session_01PNJvEoaAQrso9gbSH5XGUH` | [Kinetra-Lab#958](https://github.com/SMB-M87/Kinetra-Lab/issues/958) | $13.12 | 156 |
| `session_01X7aQDGMqpPf5DxcCMD2NB5` | [Kinetra-Lab#1452](https://github.com/SMB-M87/Kinetra-Lab/issues/1452) | $13.11 | 200 |
| `session_01X7aQDFuMNqRmm4t6wXTUjo` | [Kinetra#797](https://github.com/SMB-M87/Kinetra/issues/797), [Kinetra-Lab#1409](https://github.com/SMB-M87/Kinetra-Lab/issues/1409) | $12.99 | 183 |
| `session_01PNJvEmnXVijD7fTCPTUp3k` | [Kinetra-Lab#797](https://github.com/SMB-M87/Kinetra-Lab/issues/797) | $12.96 | 174 |
| `session_01PNJvEm1t9eDDiT57YK2SLZ` | [Kinetra#602](https://github.com/SMB-M87/Kinetra/issues/602), [Kinetra#608](https://github.com/SMB-M87/Kinetra/issues/608) | $12.93 | 135 |
| `session_01X7aQDCrwvokQrSqXSX39EB` | [Kinetra-Lab#1468](https://github.com/SMB-M87/Kinetra-Lab/issues/1468) | $12.90 | 182 |
| `session_01PNJvEpMWgUsgCkJQf8JQDg` | [Kinetra#428](https://github.com/SMB-M87/Kinetra/issues/428), [Kinetra#440](https://github.com/SMB-M87/Kinetra/issues/440), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $12.89 | 116 |
| `session_01PNJvEmD1s49M2C1A3h9wNF` | [Kinetra-Lab#807](https://github.com/SMB-M87/Kinetra-Lab/issues/807) | $12.87 | 159 |
| `session_01X7aQDGP7U7P4r5XkD1peUk` | [Kinetra#285](https://github.com/SMB-M87/Kinetra/issues/285) | $12.77 | 202 |
| `session_01X7aQDDmQaf7gPH1yMZbDGj` | [Kinetra#761](https://github.com/SMB-M87/Kinetra/issues/761), [Kinetra-Lab#1367](https://github.com/SMB-M87/Kinetra-Lab/issues/1367) | $12.63 | 119 |
| `session_01X7aQDGZAxrkgZ8K6hbBM6a` | [Kinetra-Lab#1694](https://github.com/SMB-M87/Kinetra-Lab/issues/1694) | $12.60 | 129 |
| `session_01PNJvEpuuLKVWgxxvx245tn` | [Kinetra-Lab#771](https://github.com/SMB-M87/Kinetra-Lab/issues/771) | $12.57 | 176 |
| `session_01PNJvEpNZSQMaQe3QNLd1e9` | [Kinetra-Lab#1379](https://github.com/SMB-M87/Kinetra-Lab/issues/1379) | $12.57 | 191 |
| `session_01X7aQDEJCz2Q2uBiryR2FQE` | [Kinetra#863](https://github.com/SMB-M87/Kinetra/issues/863) | $12.48 | 197 |
| `session_01PNJvEm1seCSYZGBdRdmihX` | [Kinetra-Lab#1040](https://github.com/SMB-M87/Kinetra-Lab/issues/1040) | $12.40 | 120 |
| `session_01PNJvEoAvfLjZkq4wrdgo5J` | [Kinetra#351](https://github.com/SMB-M87/Kinetra/issues/351), [Kinetra-Lab#821](https://github.com/SMB-M87/Kinetra-Lab/issues/821) | $12.16 | 116 |
| `session_01PNJvEoPDMM1LJWrAC1XM8p` | [Kinetra-Lab#1313](https://github.com/SMB-M87/Kinetra-Lab/issues/1313) | $12.15 | 197 |
| `session_01X7aQDCPxTe9JdwJqW7g2hc` | [Kinetra#787](https://github.com/SMB-M87/Kinetra/issues/787), [Kinetra#812](https://github.com/SMB-M87/Kinetra/issues/812), [Kinetra#818](https://github.com/SMB-M87/Kinetra/issues/818), [Kinetra-Lab#1422](https://github.com/SMB-M87/Kinetra-Lab/issues/1422) | $12.14 | 136 |
| `session_01X7aQDGnC3g8GoBjZ9PLvtc` | [Kinetra-Lab#1518](https://github.com/SMB-M87/Kinetra-Lab/issues/1518) | $11.97 | 187 |
| `session_01PNJvEpPjsncehdFKcJTFW3` | [Kinetra#728](https://github.com/SMB-M87/Kinetra/issues/728), [Kinetra#729](https://github.com/SMB-M87/Kinetra/issues/729), [Kinetra-Lab#1316](https://github.com/SMB-M87/Kinetra-Lab/issues/1316), [Kinetra-Lab#1347](https://github.com/SMB-M87/Kinetra-Lab/issues/1347), [Kinetra-Lab#1351](https://github.com/SMB-M87/Kinetra-Lab/issues/1351) | $11.97 | 198 |
| `session_01PNJvEpqomav2kzEXnVwniK` | [Kinetra-Lab#788](https://github.com/SMB-M87/Kinetra-Lab/issues/788), [Kinetra-Lab#789](https://github.com/SMB-M87/Kinetra-Lab/issues/789), [Kinetra-Lab#790](https://github.com/SMB-M87/Kinetra-Lab/issues/790) | $11.91 | 161 |
| `session_01PNJvEkgJuk37oFKXWrzVPy` | [Kinetra#128](https://github.com/SMB-M87/Kinetra/issues/128), [Kinetra#677](https://github.com/SMB-M87/Kinetra/issues/677) | $11.88 | 198 |
| `session_01PNJvEoUR8TbPauadJhB8qQ` | [Kinetra-Lab#1424](https://github.com/SMB-M87/Kinetra-Lab/issues/1424) | $11.87 | 150 |
| `session_01PNJvEpsu2zystqMFWvoVVr` | [Kinetra-Lab#884](https://github.com/SMB-M87/Kinetra-Lab/issues/884), [Kinetra-Lab#913](https://github.com/SMB-M87/Kinetra-Lab/issues/913) | $11.79 | 103 |
| `session_01X7aQDFEYWCgBtmCKUcJcFd` | [Kinetra-Lab#1571](https://github.com/SMB-M87/Kinetra-Lab/issues/1571) | $11.74 | 154 |
| `session_01X7aQDDcbWYmsa4Xx4qiNG9` | [Kinetra-Lab#1655](https://github.com/SMB-M87/Kinetra-Lab/issues/1655) | $11.69 | 142 |
| `session_01PNJvEmRgNdN31f2WC5H3bW` | [Kinetra#870](https://github.com/SMB-M87/Kinetra/issues/870), [Kinetra#886](https://github.com/SMB-M87/Kinetra/issues/886) | $11.67 | 171 |
| `session_01PNJvEp1pVqG1kqcYkTyYUX` | [Kinetra#498](https://github.com/SMB-M87/Kinetra/issues/498), [Kinetra-Lab#1063](https://github.com/SMB-M87/Kinetra-Lab/issues/1063), [Kinetra-Lab#1064](https://github.com/SMB-M87/Kinetra-Lab/issues/1064), [Kinetra-Lab#1066](https://github.com/SMB-M87/Kinetra-Lab/issues/1066) | $11.63 | 119 |
| `session_01X7aQDC8t6rrSyzzwAzY5bx` | [Kinetra-Lab#1420](https://github.com/SMB-M87/Kinetra-Lab/issues/1420) | $11.60 | 211 |
| `session_01PNJvEmn2Um17rgEjjg1Dc3` | [Kinetra#428](https://github.com/SMB-M87/Kinetra/issues/428) | $11.42 | 71 |
| `session_01PNJvEn5G5LiS4FE3h5FQGW` | [Kinetra-Lab#1300](https://github.com/SMB-M87/Kinetra-Lab/issues/1300), [Kinetra-Lab#1308](https://github.com/SMB-M87/Kinetra-Lab/issues/1308) | $11.20 | 121 |
| `session_01PNJvEkipyCMD9CRksCu6NK` | [Kinetra-Lab#501](https://github.com/SMB-M87/Kinetra-Lab/issues/501), [Kinetra-Lab#804](https://github.com/SMB-M87/Kinetra-Lab/issues/804) | $11.12 | 117 |
| `session_01PNJvEkyvKMdyqMaXASX9GL` | [Kinetra-Lab#979](https://github.com/SMB-M87/Kinetra-Lab/issues/979) | $11.02 | 112 |
| `session_01PNJvEkRZeZdWUX4Mv4h6Dw` | [Kinetra#407](https://github.com/SMB-M87/Kinetra/issues/407), [Kinetra-Lab#966](https://github.com/SMB-M87/Kinetra-Lab/issues/966) | $11.02 | 115 |
| `session_01PNJvEoVgHHnnYCdGy6SC74` | [Kinetra-Lab#965](https://github.com/SMB-M87/Kinetra-Lab/issues/965) | $10.93 | 134 |
| `session_01PNJvEpSCTPv9ANZV2MFdJg` | [Kinetra-Lab#262](https://github.com/SMB-M87/Kinetra-Lab/issues/262) | $10.90 | 155 |
| `session_01X7aQDGS1bVQzogwkkWU6o3` | [Kinetra-Lab#1531](https://github.com/SMB-M87/Kinetra-Lab/issues/1531) | $10.89 | 106 |
| `session_01PNJvEodVpwXMhY2ftoSoV7` | [Kinetra-Lab#898](https://github.com/SMB-M87/Kinetra-Lab/issues/898) | $10.87 | 152 |
| `session_01PNJvEnxZH4WNMzUQZ5oyF3` | [Kinetra-Lab#1767](https://github.com/SMB-M87/Kinetra-Lab/issues/1767) | $10.85 | 117 |
| `session_01PNJvEnGGbeDTtnQaGw1GUP` | [Kinetra#835](https://github.com/SMB-M87/Kinetra/issues/835), [Kinetra-Lab#1469](https://github.com/SMB-M87/Kinetra-Lab/issues/1469) | $10.81 | 97 |
| `session_01PNJvEmULc3Xi1FaFgxj2Dz` | [Kinetra-Lab#984](https://github.com/SMB-M87/Kinetra-Lab/issues/984) | $10.76 | 98 |
| `session_01PNJvEku8azrfcVndYkrZHs` | [Kinetra-Lab#805](https://github.com/SMB-M87/Kinetra-Lab/issues/805) | $10.76 | 129 |
| `session_01PNJvEp5UXQtMfa3UdsXhkr` | [Kinetra-Lab#1502](https://github.com/SMB-M87/Kinetra-Lab/issues/1502) | $10.71 | 99 |
| `session_01PNJvEm4Phz2L1wWm9odpcW` | [Kinetra-Lab#1487](https://github.com/SMB-M87/Kinetra-Lab/issues/1487), [Kinetra-Lab#1492](https://github.com/SMB-M87/Kinetra-Lab/issues/1492), [Kinetra-Lab#644](https://github.com/SMB-M87/Kinetra-Lab/issues/644) | $10.69 | 115 |
| `session_01PNJvEnC7Kjzms2Zq9bSCxX` | [Kinetra-Lab#1389](https://github.com/SMB-M87/Kinetra-Lab/issues/1389) | $10.66 | 173 |
| `session_01PNJvEn7gRvZdbmDPNQoUMQ` | [Kinetra-Lab#976](https://github.com/SMB-M87/Kinetra-Lab/issues/976) | $10.59 | 103 |
| `session_01PNJvEnHgBjbQtkwnapLXKs` | [Kinetra-Lab#838](https://github.com/SMB-M87/Kinetra-Lab/issues/838) | $10.58 | 150 |
| `session_01PNJvEnxiwMy3BbttNbTdNn` | [Kinetra-Lab#905](https://github.com/SMB-M87/Kinetra-Lab/issues/905) | $10.44 | 143 |
| `session_01PNJvEprQVbjMGT2puyVEQu` | [Kinetra#937](https://github.com/SMB-M87/Kinetra/issues/937), [Kinetra#948](https://github.com/SMB-M87/Kinetra/issues/948), [Kinetra-Lab#1736](https://github.com/SMB-M87/Kinetra-Lab/issues/1736) | $10.40 | 162 |
| `session_01PNJvEpU3qXxDvxzKSpmDRh` | [Kinetra-Lab#1470](https://github.com/SMB-M87/Kinetra-Lab/issues/1470) | $10.40 | 130 |
| `session_01PNJvEmTZynbdUVUi7VEjyZ` | [Kinetra#457](https://github.com/SMB-M87/Kinetra/issues/457), [Kinetra#459](https://github.com/SMB-M87/Kinetra/issues/459), [Kinetra-Lab#1019](https://github.com/SMB-M87/Kinetra-Lab/issues/1019) | $10.24 | 123 |
| `session_01X7aQDEqsk5fYuEK88K1usW` | [Kinetra-Lab#1422](https://github.com/SMB-M87/Kinetra-Lab/issues/1422) | $10.13 | 105 |
| `session_01X7aQDFH5ZRq61ALuzWVTZ4` | [Kinetra#738](https://github.com/SMB-M87/Kinetra/issues/738) | $10.11 | 156 |
| `session_01PNJvEpZVVnebXe3Xji6xBJ` | [Kinetra#929](https://github.com/SMB-M87/Kinetra/issues/929) | $10.02 | 217 |
| `session_01PNJvEkKci9rwyVzQF4SpbU` | [Kinetra#402](https://github.com/SMB-M87/Kinetra/issues/402), [Kinetra#420](https://github.com/SMB-M87/Kinetra/issues/420), [Kinetra#422](https://github.com/SMB-M87/Kinetra/issues/422), [Kinetra#423](https://github.com/SMB-M87/Kinetra/issues/423), [Kinetra#424](https://github.com/SMB-M87/Kinetra/issues/424), [Kinetra#425](https://github.com/SMB-M87/Kinetra/issues/425), [Kinetra#426](https://github.com/SMB-M87/Kinetra/issues/426), [Kinetra#427](https://github.com/SMB-M87/Kinetra/issues/427), [Kinetra-Lab#993](https://github.com/SMB-M87/Kinetra-Lab/issues/993) | $10.00 | 121 |
| `session_01PNJvEntCLAKaSjunSc64j4` | [Kinetra-Lab#900](https://github.com/SMB-M87/Kinetra-Lab/issues/900) | $9.98 | 145 |
| `session_01PNJvEpdTsQXRaZCUSx9Kjq` | [Kinetra-Lab#775](https://github.com/SMB-M87/Kinetra-Lab/issues/775) | $9.92 | 134 |
| `session_01PNJvEmn7SsAnpk6sQSkfRy` | [Kinetra-Lab#1170](https://github.com/SMB-M87/Kinetra-Lab/issues/1170), [Kinetra-Lab#1224](https://github.com/SMB-M87/Kinetra-Lab/issues/1224) | $9.78 | 121 |
| `session_01PNJvEnqqhndN9KtdkFKx5A` | [Kinetra-Lab#832](https://github.com/SMB-M87/Kinetra-Lab/issues/832) | $9.72 | 110 |
| `session_01PNJvEnjvkikrztPymqSvcQ` | [Kinetra#895](https://github.com/SMB-M87/Kinetra/issues/895) | $9.71 | 153 |
| `session_01PNJvEp4Ja8XEmTXj6fTruT` | [Kinetra-Lab#803](https://github.com/SMB-M87/Kinetra-Lab/issues/803) | $9.70 | 118 |
| `session_01PNJvEpgXuudtipH9cfuDvq` | [Kinetra-Lab#1635](https://github.com/SMB-M87/Kinetra-Lab/issues/1635) | $9.54 | 179 |
| `session_01X7aQDGc9Jm2kULWU7CYzrW` | [Kinetra#794](https://github.com/SMB-M87/Kinetra/issues/794) | $9.51 | 168 |
| `session_01PNJvEn8qdRTeQ2acyY6XGy` | [Kinetra-Lab#929](https://github.com/SMB-M87/Kinetra-Lab/issues/929) | $9.31 | 123 |
| `session_01PNJvEkt3Mxn3Wiu6o8N99o` | [Kinetra#398](https://github.com/SMB-M87/Kinetra/issues/398) | $9.30 | 142 |
| `session_01PNJvEogtyVbCb7w36UTzcT` | [Kinetra-Lab#778](https://github.com/SMB-M87/Kinetra-Lab/issues/778) | $9.29 | 105 |
| `session_01PNJvEmEgq4KSvkKSi7rj9c` | [Kinetra-Lab#1696](https://github.com/SMB-M87/Kinetra-Lab/issues/1696), [Kinetra-Lab#1704](https://github.com/SMB-M87/Kinetra-Lab/issues/1704), [Kinetra-Lab#1709](https://github.com/SMB-M87/Kinetra-Lab/issues/1709), [Kinetra-Lab#262](https://github.com/SMB-M87/Kinetra-Lab/issues/262) | $9.29 | 94 |
| `session_01X7aQDF46CT5fPVzJyAQjRW` | [Kinetra#311](https://github.com/SMB-M87/Kinetra/issues/311), [Kinetra#319](https://github.com/SMB-M87/Kinetra/issues/319), [Kinetra-Lab#701](https://github.com/SMB-M87/Kinetra-Lab/issues/701) | $9.21 | 63 |
| `session_01X7aQDDnjSuf58P6anhaJMJ` | [Kinetra-Lab#1546](https://github.com/SMB-M87/Kinetra-Lab/issues/1546), [Kinetra-Lab#1576](https://github.com/SMB-M87/Kinetra-Lab/issues/1576) | $9.19 | 73 |
| `session_01PNJvEkzGQVNgcG7nLcV2tX` | [Kinetra-Lab#795](https://github.com/SMB-M87/Kinetra-Lab/issues/795) | $9.05 | 122 |
| `session_01X7aQDCSLqMtH3n6KXd5MVv` | [Kinetra#789](https://github.com/SMB-M87/Kinetra/issues/789) | $9.05 | 120 |
| `session_01PNJvEpNcuKWfefkPcZR4Lj` | [Kinetra-Lab#916](https://github.com/SMB-M87/Kinetra-Lab/issues/916) | $9.01 | 107 |
| `session_01PNJvEktQgqz4D9Vsi6MXqs` | [Kinetra-Lab#825](https://github.com/SMB-M87/Kinetra-Lab/issues/825) | $9.01 | 110 |
| `session_01PNJvEpqYAAjZAU6Vtbnfvu` | [Kinetra-Lab#809](https://github.com/SMB-M87/Kinetra-Lab/issues/809) | $8.91 | 96 |
| `session_01X7aQDGcEG8sWTW5Zqsnran` | [Kinetra-Lab#1419](https://github.com/SMB-M87/Kinetra-Lab/issues/1419) | $8.83 | 121 |
| `session_01PNJvEn6oLo15qPUFoLF527` | [Kinetra-Lab#808](https://github.com/SMB-M87/Kinetra-Lab/issues/808) | $8.81 | 109 |
| `session_01PNJvEmsX8TTwbgPEhzut2r` | [Kinetra#337](https://github.com/SMB-M87/Kinetra/issues/337), [Kinetra-Lab#787](https://github.com/SMB-M87/Kinetra-Lab/issues/787) | $8.75 | 112 |
| `session_01X7aQDDVvR3DgYHwAp4Zv2R` | [Kinetra#777](https://github.com/SMB-M87/Kinetra/issues/777) | $8.75 | 120 |
| `session_01X7aQDFU3cHnGkGNGJSZb33` | [Kinetra#854](https://github.com/SMB-M87/Kinetra/issues/854), [Kinetra#861](https://github.com/SMB-M87/Kinetra/issues/861), [Kinetra#869](https://github.com/SMB-M87/Kinetra/issues/869) | $8.74 | 114 |
| `session_01PNJvEoGPL5tCjon8RUPZ44` | [Kinetra#338](https://github.com/SMB-M87/Kinetra/issues/338) | $8.62 | 135 |
| `session_01X7aQDECJYXGdcXkF74FUKY` | [Kinetra-Lab#1481](https://github.com/SMB-M87/Kinetra-Lab/issues/1481) | $8.62 | 119 |
| `session_01PNJvEoaNoY8qBYvkPvjgJ1` | [Kinetra-Lab#1708](https://github.com/SMB-M87/Kinetra-Lab/issues/1708) | $8.60 | 104 |
| `session_01PNJvEoHpu7d3WyJ8f8tqBE` | [Kinetra-Lab#1139](https://github.com/SMB-M87/Kinetra-Lab/issues/1139) | $8.58 | 107 |
| `session_01PNJvEncYWBXdxUxz4VHVeE` | [Kinetra#428](https://github.com/SMB-M87/Kinetra/issues/428), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $8.56 | 66 |
| `session_01PNJvEpK8Z4TkUPjjyyPSQX` | [Kinetra-Lab#1388](https://github.com/SMB-M87/Kinetra-Lab/issues/1388) | $8.48 | 90 |
| `session_01PNJvEpsg8szxfr8jUA7dsr` | [Kinetra-Lab#1580](https://github.com/SMB-M87/Kinetra-Lab/issues/1580) | $8.47 | 84 |
| `session_01PNJvEkuqkQVzJWCe6Whmk7` | [Kinetra-Lab#1752](https://github.com/SMB-M87/Kinetra-Lab/issues/1752) | $8.47 | 60 |
| `session_01PNJvEmvcATPth91oxGSJqZ` | [Kinetra-Lab#863](https://github.com/SMB-M87/Kinetra-Lab/issues/863) | $8.44 | 235 |
| `session_01PNJvEoTChtJyKwaVJ92ho4` | [Kinetra#420](https://github.com/SMB-M87/Kinetra/issues/420) | $8.41 | 53 |
| `session_01PNJvEpacj1YCrrdbLYhfpc` | [Kinetra-Lab#869](https://github.com/SMB-M87/Kinetra-Lab/issues/869) | $8.39 | 91 |
| `session_01PNJvEp1RhPEEcq6Te6je1Y` | [Kinetra-Lab#1742](https://github.com/SMB-M87/Kinetra-Lab/issues/1742) | $8.27 | 123 |
| `session_01PNJvEoRevv5Thp861sJNx6` | [Kinetra-Lab#1649](https://github.com/SMB-M87/Kinetra-Lab/issues/1649) | $8.27 | 89 |
| `session_01PNJvEkeZEjy8Z1cvyyRs4V` | [Kinetra#328](https://github.com/SMB-M87/Kinetra/issues/328), [Kinetra#329](https://github.com/SMB-M87/Kinetra/issues/329) | $8.23 | 108 |
| `session_01PNJvEnB8YK9JYFzfEUgfDj` | [Kinetra-Lab#1666](https://github.com/SMB-M87/Kinetra-Lab/issues/1666) | $8.22 | 67 |
| `session_01PNJvEkpH8ZF2fvJ7cLNoas` | [Kinetra-Lab#816](https://github.com/SMB-M87/Kinetra-Lab/issues/816) | $8.17 | 96 |
| `session_01PNJvEq2fsffuTZTyaNqhLc` | [Kinetra-Lab#1061](https://github.com/SMB-M87/Kinetra-Lab/issues/1061) | $8.12 | 93 |
| `session_01PNJvEoTuNsmLUE5DicToLK` | [Kinetra-Lab#881](https://github.com/SMB-M87/Kinetra-Lab/issues/881) | $8.12 | 156 |
| `session_01X7aQDCRn6Sx7D7WuysgRos` | [Kinetra-Lab#1516](https://github.com/SMB-M87/Kinetra-Lab/issues/1516) | $8.10 | 92 |
| `session_01PNJvEkcfe4rShMUqYrZqWK` | [Kinetra#465](https://github.com/SMB-M87/Kinetra/issues/465), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $8.06 | 109 |
| `session_01PNJvEkGp3p7jgq4eG2LJ2v` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $8.05 | 120 |
| `session_01PNJvEma7sPCMgAM8VLpRXr` | [Kinetra#418](https://github.com/SMB-M87/Kinetra/issues/418) | $8.04 | 89 |
| `session_01PNJvEmaUi1sgTZRmD53soE` | [Kinetra#480](https://github.com/SMB-M87/Kinetra/issues/480) | $8.03 | 139 |
| `session_01PNJvEpsFMA1Ej121VpjMfn` | [Kinetra#463](https://github.com/SMB-M87/Kinetra/issues/463), [Kinetra-Lab#1038](https://github.com/SMB-M87/Kinetra-Lab/issues/1038) | $7.97 | 76 |
| `session_01X7aQDGXW1K1zjMSBZnYAfA` | [Kinetra-Lab#1475](https://github.com/SMB-M87/Kinetra-Lab/issues/1475) | $7.95 | 108 |
| `session_01PNJvEnTLrXtrac3uVusHky` | [Kinetra-Lab#972](https://github.com/SMB-M87/Kinetra-Lab/issues/972) | $7.94 | 74 |
| `session_01PNJvEmJhg7sVGyggVbgctR` | [Kinetra-Lab#1652](https://github.com/SMB-M87/Kinetra-Lab/issues/1652) | $7.93 | 76 |
| `session_01PNJvEkr1KbRqc6xKLNvfBL` | [Kinetra-Lab#978](https://github.com/SMB-M87/Kinetra-Lab/issues/978) | $7.91 | 71 |
| `session_01PNJvEokF8Ljx855LHdqYcr` | [Kinetra#408](https://github.com/SMB-M87/Kinetra/issues/408) | $7.91 | 96 |
| `session_01PNJvEodiybkjFf5Pm4u4GP` | [Kinetra-Lab#783](https://github.com/SMB-M87/Kinetra-Lab/issues/783) | $7.84 | 85 |
| `session_01X7aQDCUBi6nVAkwRYUGd9G` | [Kinetra-Lab#1410](https://github.com/SMB-M87/Kinetra-Lab/issues/1410) | $7.80 | 100 |
| `session_01PNJvEkPaLCNxn1gRqgB2af` | [Kinetra#462](https://github.com/SMB-M87/Kinetra/issues/462), [Kinetra-Lab#1025](https://github.com/SMB-M87/Kinetra-Lab/issues/1025), [Kinetra-Lab#1028](https://github.com/SMB-M87/Kinetra-Lab/issues/1028) | $7.69 | 74 |
| `session_01PNJvEmodyA8NSS1ia7h2gj` | [Kinetra#370](https://github.com/SMB-M87/Kinetra/issues/370) | $7.62 | 121 |
| `session_01PNJvEoDC6FqXo8ds9KVPxR` | [Kinetra#455](https://github.com/SMB-M87/Kinetra/issues/455) | $7.62 | 102 |
| `session_01PNJvEpoHimKqGdJre4c3Kx` | [Kinetra-Lab#1559](https://github.com/SMB-M87/Kinetra-Lab/issues/1559) | $7.57 | 110 |
| `session_01PNJvEpngWf81MV2WJqa6GT` | [Kinetra#512](https://github.com/SMB-M87/Kinetra/issues/512), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $7.56 | 143 |
| `session_01PNJvEpauLJRsedmJHKA4UZ` | [Kinetra-Lab#1394](https://github.com/SMB-M87/Kinetra-Lab/issues/1394), [Kinetra-Lab#1396](https://github.com/SMB-M87/Kinetra-Lab/issues/1396), [Kinetra-Lab#1397](https://github.com/SMB-M87/Kinetra-Lab/issues/1397), [Kinetra-Lab#1401](https://github.com/SMB-M87/Kinetra-Lab/issues/1401) | $7.53 | 78 |
| `session_01PNJvEpGSL4qCnFNUX3SNcG` | [Kinetra#341](https://github.com/SMB-M87/Kinetra/issues/341) | $7.51 | 98 |
| `session_01PNJvEotiNWjYrgbGdfWEER` | [Kinetra-Lab#800](https://github.com/SMB-M87/Kinetra-Lab/issues/800) | $7.51 | 89 |
| `session_01PNJvEpXDqFk7UhttQ4TTSQ` | [Kinetra-Lab#985](https://github.com/SMB-M87/Kinetra-Lab/issues/985) | $7.42 | 123 |
| `session_01PNJvEnvZDhjToB2D6rPwtT` | [Kinetra#456](https://github.com/SMB-M87/Kinetra/issues/456), [Kinetra-Lab#1021](https://github.com/SMB-M87/Kinetra-Lab/issues/1021) | $7.38 | 78 |
| `session_01PNJvEmpgUBjC2AQDuiJFHp` | [Kinetra-Lab#1582](https://github.com/SMB-M87/Kinetra-Lab/issues/1582) | $7.31 | 85 |
| `session_01PNJvEmJDewhkRQQyM9q7g5` | [Kinetra-Lab#873](https://github.com/SMB-M87/Kinetra-Lab/issues/873) | $7.26 | 97 |
| `session_01PNJvEpSXYtThxkzrRruvbL` | [Kinetra#403](https://github.com/SMB-M87/Kinetra/issues/403), [Kinetra#576](https://github.com/SMB-M87/Kinetra/issues/576), [Kinetra#578](https://github.com/SMB-M87/Kinetra/issues/578), [Kinetra#581](https://github.com/SMB-M87/Kinetra/issues/581) | $7.25 | 108 |
| `session_01PNJvEpyZMF8oRAi6miskiS` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $7.04 | 138 |
| `session_01PNJvEmbvXBH3eHsfo1ipFy` | [Kinetra#514](https://github.com/SMB-M87/Kinetra/issues/514), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $6.96 | 97 |
| `session_01PNJvEnNxBo1w1j9GXDYQ1B` | [Kinetra-Lab#904](https://github.com/SMB-M87/Kinetra-Lab/issues/904) | $6.96 | 98 |
| `session_01PNJvEmq3ZQX36sMh5tm6Kv` | [Kinetra-Lab#1190](https://github.com/SMB-M87/Kinetra-Lab/issues/1190) | $6.88 | 82 |
| `session_01X7aQDC2gnZBbzqAfT5PDkL` | [Kinetra-Lab#744](https://github.com/SMB-M87/Kinetra-Lab/issues/744) | $6.78 | 69 |
| `session_01PNJvEmkXCRQD5wfjUqVdya` | [Kinetra#513](https://github.com/SMB-M87/Kinetra/issues/513), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $6.76 | 148 |
| `session_01PNJvEmziU7CtfH2BQrHonq` | [Kinetra#450](https://github.com/SMB-M87/Kinetra/issues/450) | $6.59 | 94 |
| `session_01PNJvEpmHvG7qjbgao5DbPU` | [Kinetra-Lab#1466](https://github.com/SMB-M87/Kinetra-Lab/issues/1466) | $6.59 | 63 |
| `session_01PNJvEpgerfVAxUaGxcEnZL` | [Kinetra-Lab#874](https://github.com/SMB-M87/Kinetra-Lab/issues/874) | $6.55 | 122 |
| `session_01PNJvEofztkbXYQ3q2fH8eu` | [Kinetra#352](https://github.com/SMB-M87/Kinetra/issues/352) | $6.52 | 104 |
| `session_01PNJvEox23zyCwNv98BfLrp` | [Kinetra#346](https://github.com/SMB-M87/Kinetra/issues/346) | $6.50 | 99 |
| `session_01PNJvEkf1mvAFPnvRFHNEQM` | [Kinetra-Lab#1269](https://github.com/SMB-M87/Kinetra-Lab/issues/1269), [Kinetra-Lab#1272](https://github.com/SMB-M87/Kinetra-Lab/issues/1272) | $6.48 | 86 |
| `session_01PNJvEnyDD4mvp4DyoUB6xM` | [Kinetra-Lab#975](https://github.com/SMB-M87/Kinetra-Lab/issues/975) | $6.44 | 91 |
| `session_01PNJvEoHWHoc24wgWkYW46U` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $6.40 | 114 |
| `session_01PNJvEoJKfLvEqkhXHi95SL` | [Kinetra-Lab#1391](https://github.com/SMB-M87/Kinetra-Lab/issues/1391) | $6.35 | 72 |
| `session_01X7aQDFpQxk4RntZeja5sTx` | [Kinetra-Lab#1676](https://github.com/SMB-M87/Kinetra-Lab/issues/1676) | $6.34 | 72 |
| `session_01PNJvEoeh1W5UN5umKYirM9` | [Kinetra-Lab#1344](https://github.com/SMB-M87/Kinetra-Lab/issues/1344) | $6.34 | 64 |
| `session_01PNJvEnCRg4Z7gUThWsGqfE` | [Kinetra#706](https://github.com/SMB-M87/Kinetra/issues/706) | $6.29 | 85 |
| `session_01PNJvEpowum2eMiTJJcs8EN` | [Kinetra-Lab#877](https://github.com/SMB-M87/Kinetra-Lab/issues/877) | $6.28 | 72 |
| `session_01X7aQDCny4ZdYHPQWwR8Uub` | [Kinetra-Lab#745](https://github.com/SMB-M87/Kinetra-Lab/issues/745) | $6.27 | 64 |
| `session_01PNJvEmsRfso13W1Gvf1enx` | [Kinetra-Lab#878](https://github.com/SMB-M87/Kinetra-Lab/issues/878) | $6.25 | 86 |
| `session_01PNJvEmC45JmBGqnvzMAh7U` | [Kinetra#464](https://github.com/SMB-M87/Kinetra/issues/464) | $6.24 | 80 |
| `session_01PNJvEpi3TWZT5jdj6jYJzW` | [Kinetra-Lab#1676](https://github.com/SMB-M87/Kinetra-Lab/issues/1676) | $6.23 | 115 |
| `session_01PNJvEmGJZBNGWofBBJKVjp` | [Kinetra-Lab#1039](https://github.com/SMB-M87/Kinetra-Lab/issues/1039), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $6.20 | 68 |
| `session_01PNJvEmLYJiHsk932gQShKj` | [Kinetra#881](https://github.com/SMB-M87/Kinetra/issues/881), [Kinetra-Lab#1545](https://github.com/SMB-M87/Kinetra-Lab/issues/1545) | $6.15 | 63 |
| `session_01PNJvEmGbRvxWBApnasFLk6` | [Kinetra-Lab#862](https://github.com/SMB-M87/Kinetra-Lab/issues/862) | $6.11 | 110 |
| `session_01PNJvEkmfsJB7SagZN2MR2f` | [Kinetra-Lab#982](https://github.com/SMB-M87/Kinetra-Lab/issues/982) | $6.09 | 88 |
| `session_01PNJvEpfashCp8KUmqFDrYe` | [Kinetra-Lab#959](https://github.com/SMB-M87/Kinetra-Lab/issues/959) | $6.06 | 68 |
| `session_01PNJvEkfVYpbR4HjFCeKNBW` | [Kinetra#324](https://github.com/SMB-M87/Kinetra/issues/324) | $6.01 | 58 |
| `session_01PNJvEo1CX4BhR4cTgfpaMB` | [Kinetra-Lab#895](https://github.com/SMB-M87/Kinetra-Lab/issues/895) | $5.97 | 112 |
| `session_01PNJvEnMB2n72ndU4NxVAN2` | [Kinetra-Lab#880](https://github.com/SMB-M87/Kinetra-Lab/issues/880) | $5.96 | 72 |
| `session_01PNJvEpe7ZFiayjy77r5RLv` | [Kinetra#851](https://github.com/SMB-M87/Kinetra/issues/851) | $5.95 | 81 |
| `session_01PNJvEnDiopD3XyLEJa8owk` | [Kinetra-Lab#902](https://github.com/SMB-M87/Kinetra-Lab/issues/902) | $5.92 | 118 |
| `session_01PNJvEoF7w6Uvyi2X6sTUVk` | [Kinetra#348](https://github.com/SMB-M87/Kinetra/issues/348), [Kinetra-Lab#810](https://github.com/SMB-M87/Kinetra-Lab/issues/810), [Kinetra-Lab#811](https://github.com/SMB-M87/Kinetra-Lab/issues/811) | $5.92 | 93 |
| `session_01X7aQDDq565sN7c1JSCVVnH` | [Kinetra#846](https://github.com/SMB-M87/Kinetra/issues/846) | $5.90 | 113 |
| `session_01PNJvEpTdY74tkWzMKc6jJn` | [Kinetra#451](https://github.com/SMB-M87/Kinetra/issues/451), [Kinetra-Lab#1011](https://github.com/SMB-M87/Kinetra-Lab/issues/1011) | $5.85 | 64 |
| `session_01X7aQDFaQ6Kcy8zJdsLuhHf` | [Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/issues/718) | $5.80 | 64 |
| `session_01PNJvEku48Vo3r7NLZFA23j` | [Kinetra-Lab#815](https://github.com/SMB-M87/Kinetra-Lab/issues/815) | $5.78 | 74 |
| `session_01X7aQDFUintq2dgeqUB4Ycz` | [Kinetra-Lab#1504](https://github.com/SMB-M87/Kinetra-Lab/issues/1504) | $5.77 | 73 |
| `session_01PNJvEoEGpbj9bfbXT9CMww` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $5.76 | 74 |
| `session_01PNJvEnJ4mAcPgtsHD2kU7x` | [Kinetra#403](https://github.com/SMB-M87/Kinetra/issues/403) | $5.71 | 137 |
| `session_01PNJvEnQELCbkasz3r3kCNK` | [Kinetra#494](https://github.com/SMB-M87/Kinetra/issues/494) | $5.70 | 78 |
| `session_01X7aQDGH5qLFUE5tcx179F1` | [Kinetra#785](https://github.com/SMB-M87/Kinetra/issues/785) | $5.70 | 97 |
| `session_01PNJvEmxhBGaiSrT5oeTwCq` | [Kinetra#588](https://github.com/SMB-M87/Kinetra/issues/588), [Kinetra-Lab#1124](https://github.com/SMB-M87/Kinetra-Lab/issues/1124) | $5.61 | 53 |
| `session_01PNJvEkjXeJRbe7CS85utbn` | [Kinetra-Lab#908](https://github.com/SMB-M87/Kinetra-Lab/issues/908) | $5.59 | 54 |
| `session_01X7aQDDx2J8zibteKhyAtAx` | [Kinetra#783](https://github.com/SMB-M87/Kinetra/issues/783) | $5.56 | 108 |
| `session_01PNJvEotJK16x3R1mGT1qnN` | [Kinetra-Lab#969](https://github.com/SMB-M87/Kinetra-Lab/issues/969) | $5.53 | 54 |
| `session_01X7aQDD2C3UHA6J1HLFMQv7` | [Kinetra-Lab#1551](https://github.com/SMB-M87/Kinetra-Lab/issues/1551), [Kinetra-Lab#1552](https://github.com/SMB-M87/Kinetra-Lab/issues/1552) | $5.52 | 64 |
| `session_01PNJvEnqk1Nh6Qr9wq5mAmb` | [Kinetra-Lab#1545](https://github.com/SMB-M87/Kinetra-Lab/issues/1545) | $5.50 | 85 |
| `session_01PNJvEo4qo89wvc17A6NdoN` | [Kinetra-Lab#951](https://github.com/SMB-M87/Kinetra-Lab/issues/951) | $5.49 | 76 |
| `session_01X7aQDCYhKsNW4pJuASJwn9` | [Kinetra-Lab#1687](https://github.com/SMB-M87/Kinetra-Lab/issues/1687) | $5.46 | 73 |
| `session_01PNJvEmK1XtUXR7YeKGkm6E` | [Kinetra-Lab#817](https://github.com/SMB-M87/Kinetra-Lab/issues/817) | $5.45 | 65 |
| `session_01X7aQDFNrKD77yE5uCtK5wo` | [Kinetra-Lab#1486](https://github.com/SMB-M87/Kinetra-Lab/issues/1486) | $5.44 | 84 |
| `session_01PNJvEnwFtS5asZ3pRGQo6N` | [Kinetra-Lab#977](https://github.com/SMB-M87/Kinetra-Lab/issues/977) | $5.44 | 77 |
| `session_01PNJvEpnSNWxFdLNwEhTNm7` | [Kinetra-Lab#791](https://github.com/SMB-M87/Kinetra-Lab/issues/791) | $5.33 | 64 |
| `session_01PNJvEpQ7gqmLTAf7BNr8fB` | [Kinetra#344](https://github.com/SMB-M87/Kinetra/issues/344) | $5.33 | 84 |
| `session_01PNJvEpKd5XVMnfTbVD6tSE` | [Kinetra-Lab#971](https://github.com/SMB-M87/Kinetra-Lab/issues/971) | $5.31 | 52 |
| `session_01PNJvEkbTxkn2PuKoYgUBuR` | [Kinetra#742](https://github.com/SMB-M87/Kinetra/issues/742) | $5.29 | 61 |
| `session_01PNJvEoYiqPUUvdB8G4mtBT` | [Kinetra-Lab#1059](https://github.com/SMB-M87/Kinetra-Lab/issues/1059) | $5.24 | 47 |
| `session_01X7aQDFMuGXQhvbXaZvr7qS` | [Kinetra#837](https://github.com/SMB-M87/Kinetra/issues/837), [Kinetra#852](https://github.com/SMB-M87/Kinetra/issues/852) | $5.24 | 42 |
| `session_01PNJvEkEMi9LDas1uYEj8Yu` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $5.10 | 110 |
| `session_01PNJvEmms4oVY4ARCTH6fco` | [Kinetra-Lab#1433](https://github.com/SMB-M87/Kinetra-Lab/issues/1433) | $5.10 | 54 |
| `session_01PNJvEkPPS66CjrJqeoRg5k` | [Kinetra-Lab#1060](https://github.com/SMB-M87/Kinetra-Lab/issues/1060) | $5.06 | 61 |
| `session_01PNJvEkurk6xhnfVfTqWCKB` | [Kinetra#905](https://github.com/SMB-M87/Kinetra/issues/905) | $4.99 | 59 |
| `session_01PNJvEn2tSJtHgTuJE55Ryq` | [Kinetra#409](https://github.com/SMB-M87/Kinetra/issues/409) | $4.93 | 62 |
| `session_01PNJvEm5at6hTKX3RwLLSrq` | [Kinetra-Lab#796](https://github.com/SMB-M87/Kinetra-Lab/issues/796) | $4.91 | 54 |
| `session_01PNJvEptZicbPqFKzJbHWHr` | [Kinetra-Lab#1623](https://github.com/SMB-M87/Kinetra-Lab/issues/1623) | $4.81 | 57 |
| `session_01PNJvEnJxq51VVUVoRDRnHr` | [Kinetra#442](https://github.com/SMB-M87/Kinetra/issues/442) | $4.80 | 69 |
| `session_01PNJvEoCd7AvRLneBRNobsU` | [Kinetra-Lab#882](https://github.com/SMB-M87/Kinetra-Lab/issues/882) | $4.79 | 98 |
| `session_01PNJvEocrdepXUJXgApiMd3` | [Kinetra#673](https://github.com/SMB-M87/Kinetra/issues/673), [Kinetra#752](https://github.com/SMB-M87/Kinetra/issues/752) | $4.75 | 78 |
| `session_01PNJvEkrQ8geyjrbCiLMR96` | [Kinetra-Lab#1672](https://github.com/SMB-M87/Kinetra-Lab/issues/1672) | $4.72 | 55 |
| `session_01PNJvEka4sToLhi85mR5knX` | [Kinetra-Lab#860](https://github.com/SMB-M87/Kinetra-Lab/issues/860) | $4.72 | 72 |
| `session_01PNJvEn12aYBFoAipAtdJYJ` | [Kinetra-Lab#849](https://github.com/SMB-M87/Kinetra-Lab/issues/849) | $4.70 | 67 |
| `session_01X7aQDCK2J1awbSQXeRThRe` | [Kinetra#776](https://github.com/SMB-M87/Kinetra/issues/776) | $4.70 | 68 |
| `session_01PNJvEonPrqswBKH9ScQ1sf` | [Kinetra-Lab#855](https://github.com/SMB-M87/Kinetra-Lab/issues/855) | $4.69 | 71 |
| `session_01PNJvEmM7HMEMygeUWPeB6B` | [Kinetra-Lab#1603](https://github.com/SMB-M87/Kinetra-Lab/issues/1603) | $4.69 | 49 |
| `session_01PNJvEpNuGN533RLfm3sb43` | [Kinetra#509](https://github.com/SMB-M87/Kinetra/issues/509), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $4.67 | 72 |
| `session_01PNJvEmrnUJaTrCsqwTfXJj` | [Kinetra#383](https://github.com/SMB-M87/Kinetra/issues/383) | $4.64 | 73 |
| `session_01PNJvEnrAo7w3wTGZeyiz8k` | [Kinetra-Lab#1646](https://github.com/SMB-M87/Kinetra-Lab/issues/1646) | $4.60 | 61 |
| `session_01PNJvEpRWmxoUiLuMXsxXG4` | [Kinetra-Lab#1364](https://github.com/SMB-M87/Kinetra-Lab/issues/1364) | $4.60 | 45 |
| `session_01PNJvEkgvNMs6CWGkW3siwa` | [Kinetra-Lab#1029](https://github.com/SMB-M87/Kinetra-Lab/issues/1029) | $4.56 | 49 |
| `session_01PNJvEkediKp2uKj8kxATHp` | [Kinetra-Lab#852](https://github.com/SMB-M87/Kinetra-Lab/issues/852) | $4.55 | 67 |
| `session_01PNJvEpxap5AHwEBtnvUDyG` | [Kinetra-Lab#854](https://github.com/SMB-M87/Kinetra-Lab/issues/854) | $4.49 | 52 |
| `session_01PNJvEprtmPoxqUii2MNZ2h` | [Kinetra-Lab#1539](https://github.com/SMB-M87/Kinetra-Lab/issues/1539) | $4.48 | 65 |
| `session_01PNJvEovwovMY2JktuAiZjc` | [Kinetra#419](https://github.com/SMB-M87/Kinetra/issues/419) | $4.46 | 60 |
| `session_01PNJvEm87gyGRFza6M5vikM` | [Kinetra-Lab#781](https://github.com/SMB-M87/Kinetra-Lab/issues/781) | $4.41 | 50 |
| `session_01PNJvEpDt3gHZoX6Rx53d9w` | [Kinetra#353](https://github.com/SMB-M87/Kinetra/issues/353) | $4.41 | 68 |
| `session_01PNJvEnyhVKHw9RVDUf5Epd` | [Kinetra-Lab#1635](https://github.com/SMB-M87/Kinetra-Lab/issues/1635) | $4.39 | 59 |
| `session_01PNJvEpTUqyx22eT9AdBHdY` | [Kinetra-Lab#992](https://github.com/SMB-M87/Kinetra-Lab/issues/992) | $4.36 | 54 |
| `session_01PNJvEp8AzyQXc6AQneDWrD` | [Kinetra#322](https://github.com/SMB-M87/Kinetra/issues/322) | $4.34 | 52 |
| `session_01PNJvEpDwmVmcFmqYC4gVGV` | [Kinetra-Lab#879](https://github.com/SMB-M87/Kinetra-Lab/issues/879) | $4.33 | 67 |
| `session_01PNJvEn55ucSU1jQvicyUHt` | [Kinetra-Lab#1008](https://github.com/SMB-M87/Kinetra-Lab/issues/1008) | $4.29 | 57 |
| `session_01PNJvEpwHRjP1BfJgTzfse7` | [Kinetra-Lab#1069](https://github.com/SMB-M87/Kinetra-Lab/issues/1069) | $4.29 | 69 |
| `session_01PNJvEmnN4qTjRVnHMfDkFi` | [Kinetra-Lab#1014](https://github.com/SMB-M87/Kinetra-Lab/issues/1014) | $4.26 | 38 |
| `session_01PNJvEmgEjGY4dsY4byL14c` | [Kinetra-Lab#850](https://github.com/SMB-M87/Kinetra-Lab/issues/850) | $4.26 | 65 |
| `session_01PNJvEkJTG7pFHnwyiVHudE` | [Kinetra-Lab#1607](https://github.com/SMB-M87/Kinetra-Lab/issues/1607) | $4.23 | 41 |
| `session_01PNJvEkfp9iZ15hKXACAQnx` | [Kinetra#452](https://github.com/SMB-M87/Kinetra/issues/452) | $4.20 | 52 |
| `session_01PNJvEmsVtapRWRuwudht2T` | [Kinetra-Lab#1004](https://github.com/SMB-M87/Kinetra-Lab/issues/1004) | $4.18 | 54 |
| `session_01PNJvEpe7JyPDCYY9rdf4hB` | [Kinetra#413](https://github.com/SMB-M87/Kinetra/issues/413) | $4.09 | 49 |
| `session_01X7aQDDYQVLKDrz3j4qiFN7` | [Kinetra-Lab#747](https://github.com/SMB-M87/Kinetra-Lab/issues/747) | $4.04 | 55 |
| `session_01X7aQDFSjEiC485M9paxGFN` | [Kinetra#312](https://github.com/SMB-M87/Kinetra/issues/312) | $4.00 | 67 |
| `session_01X7aQDCt3urpdhGqvW7f2sJ` | [Kinetra#317](https://github.com/SMB-M87/Kinetra/issues/317) | $4.00 | 51 |
| `session_01PNJvEouZUBjCCMmznFgWQf` | [Kinetra#921](https://github.com/SMB-M87/Kinetra/issues/921) | $4.00 | 56 |
| `session_01X7aQDC4RxowqWsEwX6YqbD` | [Kinetra#784](https://github.com/SMB-M87/Kinetra/issues/784) | $3.96 | 50 |
| `session_01PNJvEkNrSJF88ozdQB544H` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699), [Kinetra-Lab#870](https://github.com/SMB-M87/Kinetra-Lab/issues/870) | $3.94 | 58 |
| `session_01PNJvEkTSkR39icLZQHnHis` | [Kinetra-Lab#923](https://github.com/SMB-M87/Kinetra-Lab/issues/923) | $3.90 | 61 |
| `session_01PNJvEpMert1G7wmrfxn41t` | [Kinetra-Lab#1143](https://github.com/SMB-M87/Kinetra-Lab/issues/1143) | $3.89 | 51 |
| `session_01PNJvEnQjbarPYPwX5fBqCW` | [Kinetra-Lab#857](https://github.com/SMB-M87/Kinetra-Lab/issues/857) | $3.85 | 60 |
| `session_01PNJvEmKFAmPRmhJ9WZx28s` | [Kinetra-Lab#1445](https://github.com/SMB-M87/Kinetra-Lab/issues/1445) | $3.83 | 52 |
| `session_01PNJvEo22dZv2QQ3ovtWjaJ` | [Kinetra-Lab#758](https://github.com/SMB-M87/Kinetra-Lab/issues/758) | $3.83 | 43 |
| `session_01PNJvEnAv8rST2WrGztddd5` | [Kinetra-Lab#1208](https://github.com/SMB-M87/Kinetra-Lab/issues/1208) | $3.82 | 55 |
| `session_01PNJvEpdW6yrEpuJk3ExPUz` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $3.81 | 53 |
| `session_01PNJvEnFF63Ts68XMeZadvg` | [Kinetra#400](https://github.com/SMB-M87/Kinetra/issues/400) | $3.76 | 25 |
| `session_01PNJvEmYpjzoVzm4Mj4i18A` | [Kinetra-Lab#1650](https://github.com/SMB-M87/Kinetra-Lab/issues/1650) | $3.74 | 47 |
| `session_01PNJvEmy8DnLUr5PGMLsquy` | [Kinetra#420](https://github.com/SMB-M87/Kinetra/issues/420), [Kinetra#455](https://github.com/SMB-M87/Kinetra/issues/455), [Kinetra#464](https://github.com/SMB-M87/Kinetra/issues/464), [Kinetra-Lab#1029](https://github.com/SMB-M87/Kinetra-Lab/issues/1029), [Kinetra-Lab#1040](https://github.com/SMB-M87/Kinetra-Lab/issues/1040), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $3.74 | 37 |
| `session_01PNJvEmxmtPZtWT3QBsqj8n` | [Kinetra-Lab#1678](https://github.com/SMB-M87/Kinetra-Lab/issues/1678) | $3.70 | 51 |
| `session_01PNJvEmMXatJTpnqDaH4Ahr` | [Kinetra#698](https://github.com/SMB-M87/Kinetra/issues/698) | $3.68 | 51 |
| `session_01PNJvEkKayW38fuw84shc58` | [Kinetra#321](https://github.com/SMB-M87/Kinetra/issues/321) | $3.61 | 43 |
| `session_01PNJvEoJ14vEhb6KmMP1R75` | [Kinetra#927](https://github.com/SMB-M87/Kinetra/issues/927) | $3.60 | 41 |
| `session_01X7aQDDuKpce5LCrJDBKL3i` | [Kinetra-Lab#743](https://github.com/SMB-M87/Kinetra-Lab/issues/743) | $3.55 | 34 |
| `session_01PNJvEmMxNqzNYmeBoRWuui` | [Kinetra#360](https://github.com/SMB-M87/Kinetra/issues/360), [Kinetra-Lab#831](https://github.com/SMB-M87/Kinetra-Lab/issues/831) | $3.54 | 37 |
| `session_01PNJvEkLZGCZs3mdKZTd8r8` | [Kinetra-Lab#1585](https://github.com/SMB-M87/Kinetra-Lab/issues/1585) | $3.49 | 40 |
| `session_01X7aQDFg1SyDkmEqM686kaf` | [Kinetra#270](https://github.com/SMB-M87/Kinetra/issues/270), [Kinetra-Lab#707](https://github.com/SMB-M87/Kinetra-Lab/issues/707) | $3.48 | 57 |
| `session_01X7aQDFhTWQ9CHuzdzVqyyZ` | [Kinetra#310](https://github.com/SMB-M87/Kinetra/issues/310) | $3.47 | 61 |
| `session_01PNJvEkw4gTsL2umRJjzNbh` | [Kinetra-Lab#1729](https://github.com/SMB-M87/Kinetra-Lab/issues/1729) | $3.46 | 42 |
| `session_01X7aQDGArXMc2tFLVbAnz8Y` | [Kinetra-Lab#1417](https://github.com/SMB-M87/Kinetra-Lab/issues/1417) | $3.45 | 53 |
| `session_01PNJvEmGJZSaVA3dgzFH1X8` | [Kinetra#642](https://github.com/SMB-M87/Kinetra/issues/642) | $3.42 | 32 |
| `session_01PNJvEnR4BnznJ4wMB4sq3C` | [Kinetra-Lab#1261](https://github.com/SMB-M87/Kinetra-Lab/issues/1261) | $3.40 | 41 |
| `session_01X7aQDDAwucKteiXn9C4QMJ` | [Kinetra#293](https://github.com/SMB-M87/Kinetra/issues/293) | $3.39 | 60 |
| `session_01X7aQDDA8nnEH4ZbaAQBcvM` | [Kinetra#315](https://github.com/SMB-M87/Kinetra/issues/315) | $3.39 | 69 |
| `session_01PNJvEo4pZR5ZHUEU7UXUvK` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $3.36 | 57 |
| `session_01PNJvEpV5b4oRsUsSgmWgJx` | [Kinetra-Lab#1653](https://github.com/SMB-M87/Kinetra-Lab/issues/1653) | $3.36 | 47 |
| `session_01PNJvEnhCJTqcUWc79PCFT2` | [Kinetra-Lab#1643](https://github.com/SMB-M87/Kinetra-Lab/issues/1643) | $3.35 | 38 |
| `session_01PNJvEowhhwXuWnyATx7f4Y` | [Kinetra#415](https://github.com/SMB-M87/Kinetra/issues/415) | $3.35 | 57 |
| `session_01PNJvEmtAKod4GYPSS7ENFc` | [Kinetra#477](https://github.com/SMB-M87/Kinetra/issues/477), [Kinetra#479](https://github.com/SMB-M87/Kinetra/issues/479) | $3.33 | 39 |
| `session_01X7aQDEnT7rVijkJzcQ7Z9g` | [Kinetra#313](https://github.com/SMB-M87/Kinetra/issues/313) | $3.32 | 52 |
| `session_01X7aQDEVsiYQ3Sdr4kXAqj7` | [Kinetra#931](https://github.com/SMB-M87/Kinetra/issues/931), [Kinetra-Lab#1685](https://github.com/SMB-M87/Kinetra-Lab/issues/1685) | $3.28 | 60 |
| `session_01PNJvEmiW9vp249ZPeKkzTF` | [Kinetra#500](https://github.com/SMB-M87/Kinetra/issues/500) | $3.26 | 40 |
| `session_01PNJvEkKznm1DbfCHG5ZEqj` | [Kinetra-Lab#1385](https://github.com/SMB-M87/Kinetra-Lab/issues/1385) | $3.24 | 29 |
| `session_01PNJvEkNkDzvkrDauUzqyov` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $3.23 | 47 |
| `session_01PNJvEq3Tm2WyjwD6FEE7wq` | [Kinetra#855](https://github.com/SMB-M87/Kinetra/issues/855) | $3.19 | 42 |
| `session_01PNJvEnLzs7XtN2UE3crFwi` | [Kinetra#460](https://github.com/SMB-M87/Kinetra/issues/460) | $3.17 | 52 |
| `session_01PNJvEo3i5vdobJgdVX3TtB` | [Kinetra#399](https://github.com/SMB-M87/Kinetra/issues/399) | $3.13 | 44 |
| `session_01PNJvEksKSes2Wvop21FZiw` | [Kinetra#475](https://github.com/SMB-M87/Kinetra/issues/475), [Kinetra-Lab#1051](https://github.com/SMB-M87/Kinetra-Lab/issues/1051) | $3.11 | 38 |
| `session_01PNJvEp48uEN2LbrUuYnkRe` | [Kinetra#892](https://github.com/SMB-M87/Kinetra/issues/892) | $3.06 | 37 |
| `session_01X7aQDF1csxZ7eaKsekW3EE` | [Kinetra-Lab#1294](https://github.com/SMB-M87/Kinetra-Lab/issues/1294) | $3.00 | 42 |
| `session_01PNJvEmNZLz8KBFjRWCmfQ6` | [Kinetra-Lab#1016](https://github.com/SMB-M87/Kinetra-Lab/issues/1016) | $2.96 | 28 |
| `session_01PNJvEmH7BYeDU9Lx3CnZns` | [Kinetra-Lab#774](https://github.com/SMB-M87/Kinetra-Lab/issues/774) | $2.92 | 35 |
| `session_01PNJvEkwiNcRZdRWHaaKakW` | [Kinetra-Lab#1459](https://github.com/SMB-M87/Kinetra-Lab/issues/1459) | $2.92 | 34 |
| `session_01PNJvEpuWn2w45Qa9Cge9UP` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $2.88 | 31 |
| `session_01PNJvEmPH1ouwoe2S4NBFY3` | [Kinetra-Lab#953](https://github.com/SMB-M87/Kinetra-Lab/issues/953) | $2.85 | 34 |
| `session_01PNJvEocP6qzqy6KGgYzoaB` | [Kinetra#359](https://github.com/SMB-M87/Kinetra/issues/359) | $2.84 | 55 |
| `session_01PNJvEmnHre6yn2fUr12SkB` | [Kinetra#637](https://github.com/SMB-M87/Kinetra/issues/637) | $2.81 | 34 |
| `session_01X7aQDC8o8vUehzntifFMLm` | [Kinetra-Lab#1514](https://github.com/SMB-M87/Kinetra-Lab/issues/1514) | $2.80 | 33 |
| `session_01PNJvEnwtbM1rgFnEPB5XPo` | [Kinetra#488](https://github.com/SMB-M87/Kinetra/issues/488) | $2.80 | 28 |
| `session_01PNJvEnx5FpP4RHJtLHV2CE` | [Kinetra#397](https://github.com/SMB-M87/Kinetra/issues/397) | $2.78 | 45 |
| `session_01PNJvEp4DdEm8kR1vMefQyc` | [Kinetra-Lab#1353](https://github.com/SMB-M87/Kinetra-Lab/issues/1353) | $2.76 | 39 |
| `session_01PNJvEmBYK9S1TfKSLrqAfb` | [Kinetra#942](https://github.com/SMB-M87/Kinetra/issues/942) | $2.76 | 28 |
| `session_01PNJvEnFbftprHpM4HTiQnL` | [Kinetra-Lab#926](https://github.com/SMB-M87/Kinetra-Lab/issues/926) | $2.73 | 44 |
| `session_01X7aQDFhFMThPC1QUzg1XxW` | [Kinetra#867](https://github.com/SMB-M87/Kinetra/issues/867), [Kinetra#917](https://github.com/SMB-M87/Kinetra/issues/917) | $2.71 | 30 |
| `session_01PNJvEpaPaMERPGrPNRubnA` | [Kinetra-Lab#924](https://github.com/SMB-M87/Kinetra-Lab/issues/924) | $2.70 | 51 |
| `session_01PNJvEpzNTpG4KGp3qoVbYw` | [Kinetra-Lab#952](https://github.com/SMB-M87/Kinetra-Lab/issues/952) | $2.68 | 32 |
| `session_01PNJvEnn9hneVBRHMQM1dFs` | [Kinetra-Lab#1726](https://github.com/SMB-M87/Kinetra-Lab/issues/1726) | $2.68 | 24 |
| `session_01X7aQDGcJiXuJaBDVeA5gJG` | [Kinetra#275](https://github.com/SMB-M87/Kinetra/issues/275) | $2.66 | 47 |
| `session_01PNJvEoZE75q84XoAYhfUev` | [Kinetra#374](https://github.com/SMB-M87/Kinetra/issues/374) | $2.65 | 31 |
| `session_01X7aQDDQQmzNzWrACKiE1o8` | [Kinetra#264](https://github.com/SMB-M87/Kinetra/issues/264) | $2.61 | 37 |
| `session_01X7aQDC3RgXE9SQxMFJEaUX` | [Kinetra#314](https://github.com/SMB-M87/Kinetra/issues/314) | $2.60 | 37 |
| `session_01PNJvEm1ZYBfbngrmR2wZho` | [Kinetra#323](https://github.com/SMB-M87/Kinetra/issues/323) | $2.58 | 38 |
| `session_01PNJvEoavo4y1K7VtCFR4N4` | [Kinetra-Lab#872](https://github.com/SMB-M87/Kinetra-Lab/issues/872) | $2.55 | 40 |
| `session_01X7aQDDGxK42BTW4xLLX92D` | [Kinetra#265](https://github.com/SMB-M87/Kinetra/issues/265) | $2.55 | 59 |
| `session_01PNJvEnWwfMr1YNHQEg85Fk` | [Kinetra-Lab#763](https://github.com/SMB-M87/Kinetra-Lab/issues/763), [Kinetra-Lab#765](https://github.com/SMB-M87/Kinetra-Lab/issues/765) | $2.49 | 33 |
| `session_01PNJvEkK1FwuJs1m5yW22T4` | [Kinetra#393](https://github.com/SMB-M87/Kinetra/issues/393) | $2.43 | 32 |
| `session_01PNJvEmkMHSycKUnp6LcU4G` | [Kinetra#390](https://github.com/SMB-M87/Kinetra/issues/390) | $2.42 | 30 |
| `session_01PNJvEmLvNa75ZovtkYbKjc` | [Kinetra#411](https://github.com/SMB-M87/Kinetra/issues/411) | $2.42 | 27 |
| `session_01X7aQDFqwVAzJVZZhjPKTis` | [Kinetra#902](https://github.com/SMB-M87/Kinetra/issues/902) | $2.41 | 26 |
| `session_01PNJvEkosaGZeEYUDVVBsdK` | [Kinetra-Lab#974](https://github.com/SMB-M87/Kinetra-Lab/issues/974) | $2.40 | 24 |
| `session_01X7aQDCYAKVMv3Vq9Bgcyqf` | [Kinetra#309](https://github.com/SMB-M87/Kinetra/issues/309) | $2.40 | 41 |
| `session_01PNJvEpocK2qtX52mkSMcA6` | [Kinetra#342](https://github.com/SMB-M87/Kinetra/issues/342), [Kinetra-Lab#793](https://github.com/SMB-M87/Kinetra-Lab/issues/793) | $2.38 | 26 |
| `session_01PNJvEkW8EhUzAVXJ8Nvoqs` | [Kinetra#583](https://github.com/SMB-M87/Kinetra/issues/583) | $2.35 | 30 |
| `session_01PNJvEnsaderAAFCTL4w33w` | [Kinetra#834](https://github.com/SMB-M87/Kinetra/issues/834), [Kinetra-Lab#1491](https://github.com/SMB-M87/Kinetra-Lab/issues/1491) | $2.34 | 46 |
| `session_01PNJvEpBHmyCEcZTnGr6PPe` | [Kinetra#331](https://github.com/SMB-M87/Kinetra/issues/331) | $2.33 | 34 |
| `session_01PNJvEon4mhQX5bTPEazWfb` | [Kinetra#879](https://github.com/SMB-M87/Kinetra/issues/879) | $2.29 | 27 |
| `session_01PNJvEnyeWCRsez2cR3L4ao` | [Kinetra#392](https://github.com/SMB-M87/Kinetra/issues/392) | $2.22 | 31 |
| `session_01X7aQDGZ3Wvdujm8EEu5T2x` | [Kinetra#304](https://github.com/SMB-M87/Kinetra/issues/304) | $2.19 | 26 |
| `session_01PNJvEmRgNXZWzBgmojkehF` | [Kinetra#653](https://github.com/SMB-M87/Kinetra/issues/653), [Kinetra#654](https://github.com/SMB-M87/Kinetra/issues/654) | $2.18 | 35 |
| `session_01PNJvEpPp6367xkZQcNQVJQ` | [Kinetra-Lab#917](https://github.com/SMB-M87/Kinetra-Lab/issues/917) | $2.14 | 21 |
| `session_01PNJvEpuWmWY2rHoMZGpHvF` | [Kinetra-Lab#928](https://github.com/SMB-M87/Kinetra-Lab/issues/928) | $2.14 | 28 |
| `session_01X7aQDFegpPUU11eBwzyVKF` | [Kinetra#299](https://github.com/SMB-M87/Kinetra/issues/299) | $2.11 | 22 |
| `session_01PNJvEnNRCXZyK8V9Qqh46w` | [Kinetra#621](https://github.com/SMB-M87/Kinetra/issues/621) | $2.10 | 26 |
| `session_01PNJvEnuB7qoJttgP4TpC2t` | [Kinetra-Lab#922](https://github.com/SMB-M87/Kinetra-Lab/issues/922) | $2.10 | 30 |
| `session_01PNJvEnHuLUgtpMRwP1EXNt` | [Kinetra#945](https://github.com/SMB-M87/Kinetra/issues/945) | $2.10 | 42 |
| `session_01PNJvEomN6x4mQg3o8tVBMZ` | [Kinetra-Lab#1184](https://github.com/SMB-M87/Kinetra-Lab/issues/1184) | $2.09 | 22 |
| `session_01X7aQDEZqamPmGFE3FGoBny` | [Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/issues/731) | $2.05 | 25 |
| `session_01PNJvEkKBfWoGnw1EuVoXyd` | [Kinetra#645](https://github.com/SMB-M87/Kinetra/issues/645), [Kinetra-Lab#1228](https://github.com/SMB-M87/Kinetra-Lab/issues/1228) | $2.04 | 22 |
| `session_01X7aQDFLhbRxjMhyAVUP1Wi` | [Kinetra#288](https://github.com/SMB-M87/Kinetra/issues/288) | $2.03 | 45 |
| `session_01X7aQDEJ15rVYPzo7nZ7jja` | [Kinetra#298](https://github.com/SMB-M87/Kinetra/issues/298) | $1.95 | 32 |
| `session_01PNJvEmDugsnKp623eNXCKb` | [Kinetra#725](https://github.com/SMB-M87/Kinetra/issues/725) | $1.95 | 13 |
| `session_01X7aQDC4EJcffEesW6fELM8` | [Kinetra#305](https://github.com/SMB-M87/Kinetra/issues/305) | $1.90 | 25 |
| `session_01PNJvEkkG3P5gYGSU8jB2jJ` | [Kinetra#347](https://github.com/SMB-M87/Kinetra/issues/347) | $1.87 | 26 |
| `session_01PNJvEmtXeyPEFdUribN5Mh` | [Kinetra-Lab#988](https://github.com/SMB-M87/Kinetra-Lab/issues/988) | $1.83 | 23 |
| `session_01PNJvEo7AwNEGitoNnxqqGp` | [Kinetra#417](https://github.com/SMB-M87/Kinetra/issues/417) | $1.82 | 19 |
| `session_01PNJvEoDjb5Fu9hQcQMkkws` | [Kinetra-Lab#968](https://github.com/SMB-M87/Kinetra-Lab/issues/968) | $1.82 | 32 |
| `session_01PNJvEmdGt7ZdNwp3H3PHv2` | [Kinetra-Lab#1016](https://github.com/SMB-M87/Kinetra-Lab/issues/1016) | $1.78 | 33 |
| `session_01X7aQDGFLAEUmEhmQkUmcnN` | [Kinetra#316](https://github.com/SMB-M87/Kinetra/issues/316) | $1.71 | 21 |
| `session_01PNJvEkEz9jDdA7ayEY4PqC` | [Kinetra#340](https://github.com/SMB-M87/Kinetra/issues/340) | $1.68 | 19 |
| `session_01PNJvEnW3atFb2aTnLec7Kr` | [Kinetra-Lab#799](https://github.com/SMB-M87/Kinetra-Lab/issues/799) | $1.67 | 17 |
| `session_01PNJvEoRHs9TfGj71wsKe6R` | [Kinetra#926](https://github.com/SMB-M87/Kinetra/issues/926) | $1.66 | 17 |
| `session_01PNJvEoeKgpycVT7qLqLvZi` | [Kinetra#404](https://github.com/SMB-M87/Kinetra/issues/404) | $1.63 | 25 |
| `session_01PNJvEpqCZJyaDhpt7gYsfw` | [Kinetra-Lab#1016](https://github.com/SMB-M87/Kinetra-Lab/issues/1016) | $1.61 | 18 |
| `session_01X7aQDChPCgMdKWtjEBXwTL` | [Kinetra#274](https://github.com/SMB-M87/Kinetra/issues/274) | $1.60 | 20 |
| `session_01PNJvEnnLcXtzKEqucgYvG6` | [Kinetra#362](https://github.com/SMB-M87/Kinetra/issues/362) | $1.58 | 25 |
| `session_01PNJvEpF2kPEHEGxKkRctKc` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $1.56 | 13 |
| `session_01X7aQDEHkxLbqVFDxjcDVE9` | [Kinetra#318](https://github.com/SMB-M87/Kinetra/issues/318) | $1.54 | 17 |
| `session_01PNJvEpFrrWGTcEufjHjiQ7` | [Kinetra#379](https://github.com/SMB-M87/Kinetra/issues/379) | $1.54 | 24 |
| `session_01PNJvEoNc8wRt5CqAzXfMmG` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $1.53 | 20 |
| `session_01PNJvEkcdA4aWjEKZqARJBz` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $1.52 | 18 |
| `session_01PNJvEnUfjLPFLk6p13f7JE` | [Kinetra#332](https://github.com/SMB-M87/Kinetra/issues/332) | $1.52 | 15 |
| `session_01PNJvEnyGRzMSBmAAXRn63w` | [Kinetra#388](https://github.com/SMB-M87/Kinetra/issues/388) | $1.52 | 22 |
| `session_01PNJvEpHT6We5QYuWAsHK2q` | [Kinetra-Lab#876](https://github.com/SMB-M87/Kinetra-Lab/issues/876) | $1.51 | 18 |
| `session_01PNJvEomkfFivjTPHhVmSR9` | [Kinetra-Lab#824](https://github.com/SMB-M87/Kinetra-Lab/issues/824) | $1.50 | 19 |
| `session_01PNJvEkoQ4R6iXj4bJY1oYD` | [Kinetra-Lab#989](https://github.com/SMB-M87/Kinetra-Lab/issues/989) | $1.43 | 18 |
| `session_01PNJvEmeRqWYNKfHwaY7i2L` | [Kinetra-Lab#1487](https://github.com/SMB-M87/Kinetra-Lab/issues/1487) | $1.43 | 21 |
| `session_01PNJvEmAXZ3TQTb7uRXX6iv` | [Kinetra#453](https://github.com/SMB-M87/Kinetra/issues/453) | $1.41 | 13 |
| `session_01X7aQDFmGx9cQyVdCno9qZa` | [Kinetra-Lab#734](https://github.com/SMB-M87/Kinetra-Lab/issues/734) | $1.40 | 21 |
| `session_01PNJvEkJYxmXQJpAFGZWuHT` | [Kinetra-Lab#891](https://github.com/SMB-M87/Kinetra-Lab/issues/891) | $1.38 | 15 |
| `session_01X7aQDCQsnR9w1VD2zGbCe8` | [Kinetra-Lab#730](https://github.com/SMB-M87/Kinetra-Lab/issues/730) | $1.37 | 23 |
| `session_01X7aQDGSgnaDwfUJuSaYgtW` | [Kinetra-Lab#719](https://github.com/SMB-M87/Kinetra-Lab/issues/719) | $1.26 | 15 |
| `session_01X7aQDFa9E91GudWYN5DEor` | [Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/issues/693) | $1.24 | 15 |
| `session_01PNJvEmZSCR6KtiRK865X7X` | [Kinetra-Lab#859](https://github.com/SMB-M87/Kinetra-Lab/issues/859) | $1.18 | 12 |
| `session_01PNJvEmErFVnSmZz1Kz8uqe` | [Kinetra#382](https://github.com/SMB-M87/Kinetra/issues/382), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $1.17 | 14 |
| `session_01PNJvEoEduMaKJvVqYnR5Ms` | [Kinetra-Lab#834](https://github.com/SMB-M87/Kinetra-Lab/issues/834) | $1.14 | 15 |
| `session_01PNJvEoWPCS5aNmfq3QQtSJ` | [Kinetra#364](https://github.com/SMB-M87/Kinetra/issues/364) | $1.04 | 13 |
| `session_01PNJvEmEE3qNtH2sNYh9R63` | [Kinetra-Lab#948](https://github.com/SMB-M87/Kinetra-Lab/issues/948) | $1.02 | 11 |
| `session_01X7aQDE4YDpBRvUrWVR5eHe` | [Kinetra#279](https://github.com/SMB-M87/Kinetra/issues/279) | $1.01 | 14 |
| `session_01X7aQDGQVpaF4M8DHzr4YXo` | [Kinetra#271](https://github.com/SMB-M87/Kinetra/issues/271) | $1.00 | 16 |
| `session_01PNJvEmkCLtfYHNC18Szifg` | [Kinetra#386](https://github.com/SMB-M87/Kinetra/issues/386) | $0.95 | 12 |
| `session_01PNJvEpYw22ukq4cCaxrLgn` | [Kinetra-Lab#887](https://github.com/SMB-M87/Kinetra-Lab/issues/887) | $0.95 | 12 |
| `session_01PNJvEn2rD9kg6iqQxFBbNJ` | [Kinetra#384](https://github.com/SMB-M87/Kinetra/issues/384), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $0.95 | 10 |
| `session_01PNJvEp1acsM4sUSfSZ4Jga` | [Kinetra#377](https://github.com/SMB-M87/Kinetra/issues/377), [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $0.92 | 11 |
| `session_01PNJvEocChXxTyTE6LtPNUk` | [Kinetra-Lab#776](https://github.com/SMB-M87/Kinetra-Lab/issues/776) | $0.85 | 11 |
| `session_01X7aQDGBgdkwD3rpbq1Kumj` | [Kinetra-Lab#717](https://github.com/SMB-M87/Kinetra-Lab/issues/717) | $0.82 | 10 |
| `session_01X7aQDGaycK8UuQDesdMb3v` | [Kinetra#295](https://github.com/SMB-M87/Kinetra/issues/295) | $0.82 | 10 |
| `session_01PNJvEkzouDpCuwiGBe5iXu` | [Kinetra#396](https://github.com/SMB-M87/Kinetra/issues/396) | $0.77 | 8 |
| `session_01X7aQDELZNrnxs8fFmDmqP2` | [Kinetra#308](https://github.com/SMB-M87/Kinetra/issues/308) | $0.75 | 7 |
| `session_01PNJvEp3QGBXX97iuKzo6Fy` | [Kinetra-Lab#933](https://github.com/SMB-M87/Kinetra-Lab/issues/933) | $0.74 | 7 |
| `session_01X7aQDGKSiV1x3Nmft6vb5m` | [Kinetra#291](https://github.com/SMB-M87/Kinetra/issues/291) | $0.73 | 10 |
| `session_01PNJvEpT3JhUaBiTGiHse5u` | [Kinetra-Lab#840](https://github.com/SMB-M87/Kinetra-Lab/issues/840) | $0.71 | 10 |
| `session_01PNJvEnPm4ECZ9GSe4CbzN3` | [Kinetra-Lab#988](https://github.com/SMB-M87/Kinetra-Lab/issues/988) | $0.69 | 10 |
| `session_01X7aQDCZFJmNkdZPLX6snAY` | [Kinetra#286](https://github.com/SMB-M87/Kinetra/issues/286) | $0.67 | 10 |
| `session_01PNJvEmpW49rmb5Rv3Uhosy` | [Kinetra#458](https://github.com/SMB-M87/Kinetra/issues/458) | $0.66 | 6 |
| `session_01PNJvEoPTjLnfMvnVMqkTnc` | [Kinetra#406](https://github.com/SMB-M87/Kinetra/issues/406) | $0.63 | 5 |
| `session_01X7aQDFmVbLARDEfWvFzx1D` | [Kinetra#283](https://github.com/SMB-M87/Kinetra/issues/283) | $0.63 | 6 |
| `session_01X7aQDFpRx5qc8yGrdzogxa` | [Kinetra#277](https://github.com/SMB-M87/Kinetra/issues/277) | $0.63 | 7 |
| `session_01X7aQDG5tPPJvtocnvqEgpk` | [Kinetra-Lab#742](https://github.com/SMB-M87/Kinetra-Lab/issues/742) | $0.62 | 6 |
| `session_01X7aQDG2cRp7ejVCD4zCSXK` | [Kinetra#303](https://github.com/SMB-M87/Kinetra/issues/303) | $0.62 | 6 |
| `session_01PNJvEmhRfTSE6ExAyCuR4G` | [Kinetra#349](https://github.com/SMB-M87/Kinetra/issues/349), [Kinetra-Lab#818](https://github.com/SMB-M87/Kinetra-Lab/issues/818) | $0.62 | 8 |
| `session_01PNJvEotN3TEaaq4dRy1Jez` | [Kinetra#327](https://github.com/SMB-M87/Kinetra/issues/327) | $0.61 | 6 |
| `session_01X7aQDCuUUWFrb6qVNTh4zt` | [Kinetra#269](https://github.com/SMB-M87/Kinetra/issues/269) | $0.61 | 7 |
| `session_01X7aQDEUyeBUY8AEFW97R7b` | [Kinetra-Lab#725](https://github.com/SMB-M87/Kinetra-Lab/issues/725) | $0.58 | 6 |
| `session_01PNJvEmsY7tBdMSpfiJkpXm` | [Kinetra#672](https://github.com/SMB-M87/Kinetra/issues/672) | $0.56 | 5 |
| `session_01X7aQDEUJCteg3GT2reoqAG` | [Kinetra#281](https://github.com/SMB-M87/Kinetra/issues/281) | $0.53 | 7 |
| `session_01PNJvEkcuXL2gTp5ctH3nEB` | [Kinetra#326](https://github.com/SMB-M87/Kinetra/issues/326) | $0.45 | 4 |
| `session_01PNJvEmg169ZP8AM78847zX` | [Kinetra#403](https://github.com/SMB-M87/Kinetra/issues/403) | $0.40 | 4 |
| `session_01PNJvEpiDNuDngZqeJcqiHo` | [Kinetra-Lab#960](https://github.com/SMB-M87/Kinetra-Lab/issues/960) | $0.33 | 3 |
| `session_01PNJvEoDyxx5NEk2mS1MnEW` | [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | $0.20 | 2 |

## Per pull request or issue

Each role's spend on the place; *Found* is the findings of the tester and the reviewer.

| Where | Sprint | Spent | Worker | Tester | Reviewer | Other | Found (tester / reviewer) | Pages written |
|---|---|---|---|---|---|---|---|---|
| [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | v0.3.0 | $671.85 | $119.05 | $35.75 | $45.03 | $472.02 | 0 / 0 | 9,509 |
| [Kinetra-Lab#1554](https://github.com/SMB-M87/Kinetra-Lab/issues/1554) | v0.3.0 | $152.13 | $152.13 | — | — | — | — / — | 1,365 |
| [Kinetra#912](https://github.com/SMB-M87/Kinetra/issues/912) | no milestone | $84.88 | $84.88 | — | — | — | — / — | 1,013 |
| [Kinetra#860](https://github.com/SMB-M87/Kinetra/issues/860) | no milestone | $81.43 | $81.43 | — | — | — | — / — | 830 |
| [Kinetra-Lab#1563](https://github.com/SMB-M87/Kinetra-Lab/issues/1563) | no milestone | $80.22 | $55.54 | — | $24.68 | — | — / 4 | 852 |
| [Kinetra#663](https://github.com/SMB-M87/Kinetra/issues/663) | v0.3.0 | $76.16 | $73.30 | — | $2.86 | — | — / 2 | 1,914 |
| [Kinetra#866](https://github.com/SMB-M87/Kinetra/issues/866) | no milestone | $68.50 | $67.84 | — | $0.66 | — | — / 0 | 1,167 |
| [Kinetra-Lab#1737](https://github.com/SMB-M87/Kinetra-Lab/issues/1737) | no milestone | $67.77 | $67.77 | — | — | — | — / — | 419 |
| [Kinetra-Lab#1259](https://github.com/SMB-M87/Kinetra-Lab/issues/1259) | v0.3.0 | $63.70 | $47.92 | $3.66 | $12.12 | — | 4 / 9 | 994 |
| [Kinetra-Lab#1508](https://github.com/SMB-M87/Kinetra-Lab/issues/1508) | no milestone | $60.48 | $60.48 | — | — | — | — / — | 830 |
| [Kinetra-Lab#1341](https://github.com/SMB-M87/Kinetra-Lab/issues/1341) | no milestone | $58.98 | $50.48 | — | $8.51 | — | — / 2 | 774 |
| [Kinetra#262](https://github.com/SMB-M87/Kinetra/issues/262) | no milestone | $58.86 | — | — | — | $58.86 | — / — | 688 |
| [Kinetra-Lab#1609](https://github.com/SMB-M87/Kinetra-Lab/issues/1609) | no milestone | $56.47 | $56.47 | — | — | — | — / — | 443 |
| [Kinetra-Lab#1553](https://github.com/SMB-M87/Kinetra-Lab/issues/1553) | no milestone | $55.30 | $55.30 | — | — | — | — / — | 528 |
| [Kinetra-Lab#1539](https://github.com/SMB-M87/Kinetra-Lab/issues/1539) | v0.3.0 | $55.29 | $48.36 | — | $6.93 | — | — / 0 | 650 |
| [Kinetra-Lab#1436](https://github.com/SMB-M87/Kinetra-Lab/issues/1436) | no milestone | $52.26 | $42.04 | — | $10.22 | — | — / 4 | 826 |
| [Kinetra-Lab#644](https://github.com/SMB-M87/Kinetra-Lab/issues/644) | v0.3.0 | $52.16 | $1.44 | — | — | $50.72 | — / — | 387 |
| [Kinetra-Lab#1577](https://github.com/SMB-M87/Kinetra-Lab/issues/1577) | v0.3.0 | $51.57 | $51.57 | — | — | — | — / — | 660 |
| [Kinetra-Lab#1719](https://github.com/SMB-M87/Kinetra-Lab/issues/1719) | no milestone | $49.27 | $49.27 | — | — | — | — / — | 497 |
| [Kinetra-Lab#1472](https://github.com/SMB-M87/Kinetra-Lab/issues/1472) | no milestone | $48.02 | $48.02 | — | — | — | — / — | 582 |
| [Kinetra-Lab#1251](https://github.com/SMB-M87/Kinetra-Lab/issues/1251) | v0.3.0 | $46.72 | $39.91 | — | $6.81 | — | — / 3 | 777 |
| [Kinetra#744](https://github.com/SMB-M87/Kinetra/issues/744) | no milestone | $46.09 | $17.01 | — | $29.08 | — | — / 4 | 751 |
| [Kinetra#944](https://github.com/SMB-M87/Kinetra/issues/944) | no milestone | $46.01 | $46.01 | — | — | — | — / — | 668 |
| [Kinetra-Lab#1366](https://github.com/SMB-M87/Kinetra-Lab/issues/1366) | no milestone | $45.17 | $45.17 | — | — | — | — / — | 528 |
| [Kinetra-Lab#1753](https://github.com/SMB-M87/Kinetra-Lab/issues/1753) | v0.3.0 | $44.94 | $28.89 | — | $16.05 | — | — / 0 | 514 |
| [Kinetra-Lab#1378](https://github.com/SMB-M87/Kinetra-Lab/issues/1378) | no milestone | $43.79 | $43.79 | — | — | — | — / — | 310 |
| [Kinetra-Lab#1763](https://github.com/SMB-M87/Kinetra-Lab/issues/1763) | no milestone | $42.80 | $19.99 | — | $22.81 | — | — / 2 | 651 |
| [Kinetra-Lab#1477](https://github.com/SMB-M87/Kinetra-Lab/issues/1477) | v0.3.0 | $42.68 | $42.68 | — | — | — | — / — | 673 |
| [Kinetra#910](https://github.com/SMB-M87/Kinetra/issues/910) | no milestone | $42.27 | $32.74 | — | $9.53 | — | — / 10 | 907 |
| [Kinetra#753](https://github.com/SMB-M87/Kinetra/issues/753) | no milestone | $41.89 | $36.44 | — | $5.45 | — | — / 0 | 748 |
| [Kinetra-Lab#1654](https://github.com/SMB-M87/Kinetra-Lab/issues/1654) | no milestone | $41.69 | $39.29 | — | $2.40 | — | — / 0 | 483 |
| [Kinetra#894](https://github.com/SMB-M87/Kinetra/issues/894) | no milestone | $41.59 | $25.59 | — | $16.00 | — | — / 3 | 567 |
| [Kinetra-Lab#1045](https://github.com/SMB-M87/Kinetra-Lab/issues/1045) | v0.3.0 | $41.58 | $30.75 | $3.31 | $7.52 | — | 0 / 6 | 607 |
| [Kinetra-Lab#1165](https://github.com/SMB-M87/Kinetra-Lab/issues/1165) | v0.3.0 | $40.02 | $35.55 | — | $4.47 | — | — / 4 | 464 |
| [Kinetra-Lab#1544](https://github.com/SMB-M87/Kinetra-Lab/issues/1544) | no milestone | $39.86 | $39.86 | — | — | — | — / — | 453 |
| [Kinetra-Lab#1624](https://github.com/SMB-M87/Kinetra-Lab/issues/1624) | no milestone | $39.02 | $26.21 | — | $12.81 | — | — / 4 | 536 |
| [Kinetra-Lab#1273](https://github.com/SMB-M87/Kinetra-Lab/issues/1273) | v0.3.0 | $38.73 | $38.73 | — | — | — | — / — | 650 |
| [Kinetra-Lab#1746](https://github.com/SMB-M87/Kinetra-Lab/issues/1746) | no milestone | $38.40 | $32.60 | — | $5.81 | — | — / 0 | 679 |
| [Kinetra-Lab#1734](https://github.com/SMB-M87/Kinetra-Lab/issues/1734) | no milestone | $38.30 | $38.30 | — | — | — | — / — | 324 |
| [Kinetra-Lab#1732](https://github.com/SMB-M87/Kinetra-Lab/issues/1732) | no milestone | $37.70 | $37.70 | — | — | — | — / — | 239 |
| [Kinetra#696](https://github.com/SMB-M87/Kinetra/issues/696) | no milestone | $36.95 | $18.17 | — | $17.79 | $0.99 | — / 5 | 453 |
| [Kinetra-Lab#1438](https://github.com/SMB-M87/Kinetra-Lab/issues/1438) | v0.3.0 | $36.35 | $29.18 | — | $7.17 | — | — / 1 | 639 |
| [Kinetra#428](https://github.com/SMB-M87/Kinetra/issues/428) | no milestone | $36.10 | $34.69 | — | — | $1.41 | — / — | 304 |
| [Kinetra-Lab#1519](https://github.com/SMB-M87/Kinetra-Lab/issues/1519) | v0.3.0 | $35.54 | $26.74 | — | $8.80 | — | — / 8 | 519 |
| [Kinetra-Lab#1550](https://github.com/SMB-M87/Kinetra-Lab/issues/1550) | no milestone | $34.35 | $26.97 | — | $7.38 | — | — / 2 | 496 |
| [Kinetra-Lab#950](https://github.com/SMB-M87/Kinetra-Lab/issues/950) | v0.3.0 | $33.25 | $33.25 | — | — | — | — / — | 202 |
| [Kinetra-Lab#1527](https://github.com/SMB-M87/Kinetra-Lab/issues/1527) | no milestone | $32.92 | $32.92 | — | — | — | — / — | 522 |
| [Kinetra#589](https://github.com/SMB-M87/Kinetra/issues/589) | no milestone | $31.86 | $28.36 | — | $3.50 | — | — / 3 | 450 |
| [Kinetra-Lab#1212](https://github.com/SMB-M87/Kinetra-Lab/issues/1212) | v0.3.0 | $31.58 | $26.59 | — | $4.99 | — | — / 2 | 386 |
| [Kinetra-Lab#1639](https://github.com/SMB-M87/Kinetra-Lab/issues/1639) | no milestone | $31.16 | $17.83 | — | $13.33 | — | — / 6 | 499 |
| [Kinetra#749](https://github.com/SMB-M87/Kinetra/issues/749) | v0.3.0 | $31.14 | $31.14 | — | — | — | — / — | 412 |
| [Kinetra-Lab#1733](https://github.com/SMB-M87/Kinetra-Lab/issues/1733) | no milestone | $30.21 | $24.79 | — | $5.42 | — | — / 0 | 432 |
| [Kinetra-Lab#1562](https://github.com/SMB-M87/Kinetra-Lab/issues/1562) | no milestone | $29.81 | $29.81 | — | — | — | — / — | 117 |
| [Kinetra#746](https://github.com/SMB-M87/Kinetra/issues/746) | no milestone | $29.71 | $16.09 | — | $13.62 | — | — / 10 | 583 |
| [Kinetra-Lab#1358](https://github.com/SMB-M87/Kinetra-Lab/issues/1358) | v0.3.0 | $28.75 | $23.57 | — | $5.19 | — | — / 4 | 464 |
| [Kinetra#605](https://github.com/SMB-M87/Kinetra/issues/605) | v0.3.0 | $28.67 | $25.40 | — | $3.27 | — | — / 2 | 307 |
| [Kinetra#626](https://github.com/SMB-M87/Kinetra/issues/626) | v0.3.0 | $28.53 | $28.53 | — | — | — | — / — | 419 |
| [Kinetra-Lab#1166](https://github.com/SMB-M87/Kinetra-Lab/issues/1166) | v0.3.0 | $27.95 | $27.95 | — | — | — | — / — | 360 |
| [Kinetra-Lab#1524](https://github.com/SMB-M87/Kinetra-Lab/issues/1524) | no milestone | $27.87 | $27.87 | — | — | — | — / — | 331 |
| [Kinetra-Lab#1500](https://github.com/SMB-M87/Kinetra-Lab/issues/1500) | no milestone | $27.68 | $27.68 | — | — | — | — / — | 297 |
| [Kinetra-Lab#1455](https://github.com/SMB-M87/Kinetra-Lab/issues/1455) | v0.3.0 | $27.57 | $27.57 | — | — | — | — / — | 241 |
| [Kinetra-Lab#1121](https://github.com/SMB-M87/Kinetra-Lab/issues/1121) | v0.3.0 | $27.06 | $26.61 | — | $0.45 | — | — / 1 | 389 |
| [Kinetra-Lab#1620](https://github.com/SMB-M87/Kinetra-Lab/issues/1620) | no milestone | $27.01 | $16.11 | — | $10.90 | — | — / 6 | 439 |
| [Kinetra#496](https://github.com/SMB-M87/Kinetra/issues/496) | no milestone | $26.83 | $26.83 | — | $0.00 | — | — / 0 | 379 |
| [Kinetra#700](https://github.com/SMB-M87/Kinetra/issues/700) | no milestone | $26.60 | $20.83 | — | $5.77 | — | — / 0 | 479 |
| [Kinetra-Lab#1530](https://github.com/SMB-M87/Kinetra-Lab/issues/1530) | no milestone | $26.29 | $26.29 | — | — | — | — / — | 276 |
| [Kinetra-Lab#1462](https://github.com/SMB-M87/Kinetra-Lab/issues/1462) | no milestone | $26.13 | $26.13 | — | — | — | — / — | 455 |
| [Kinetra-Lab#1440](https://github.com/SMB-M87/Kinetra-Lab/issues/1440) | no milestone | $25.84 | $22.34 | — | $3.50 | — | — / 2 | 281 |
| [Kinetra#482](https://github.com/SMB-M87/Kinetra/issues/482) | no milestone | $25.69 | $25.69 | — | — | — | — / — | 357 |
| [Kinetra-Lab#1606](https://github.com/SMB-M87/Kinetra-Lab/issues/1606) | no milestone | $25.60 | $25.60 | — | — | — | — / — | 309 |
| [Kinetra-Lab#1534](https://github.com/SMB-M87/Kinetra-Lab/issues/1534) | no milestone | $25.09 | $25.09 | — | — | — | — / — | 542 |
| [Kinetra-Lab#1567](https://github.com/SMB-M87/Kinetra-Lab/issues/1567) | no milestone | $24.31 | $17.75 | — | $6.56 | — | — / 3 | 346 |
| [Kinetra-Lab#1140](https://github.com/SMB-M87/Kinetra-Lab/issues/1140) | v0.3.0 | $24.04 | $21.23 | $1.57 | $1.24 | — | 0 / 0 | 330 |
| [Kinetra-Lab#899](https://github.com/SMB-M87/Kinetra-Lab/issues/899) | no milestone | $23.89 | $23.89 | — | — | — | — / — | 266 |
| [Kinetra#473](https://github.com/SMB-M87/Kinetra/issues/473) | v0.3.0 | $23.53 | $20.72 | — | $2.81 | — | — / 6 | 344 |
| [Kinetra-Lab#1613](https://github.com/SMB-M87/Kinetra-Lab/issues/1613) | no milestone | $23.22 | $23.22 | — | — | — | — / — | 443 |
| [Kinetra-Lab#1074](https://github.com/SMB-M87/Kinetra-Lab/issues/1074) | v0.3.0 | $22.86 | $22.86 | — | — | — | — / — | 299 |
| [Kinetra-Lab#961](https://github.com/SMB-M87/Kinetra-Lab/issues/961) | no milestone | $22.68 | $22.68 | — | — | — | — / — | 189 |
| [Kinetra-Lab#1426](https://github.com/SMB-M87/Kinetra-Lab/issues/1426) | v0.3.0 | $22.56 | $22.56 | — | — | — | — / — | 368 |
| [Kinetra-Lab#1458](https://github.com/SMB-M87/Kinetra-Lab/issues/1458) | no milestone | $22.46 | $10.43 | — | $12.02 | — | — / 2 | 381 |
| [Kinetra#550](https://github.com/SMB-M87/Kinetra/issues/550) | no milestone | $22.30 | $22.30 | — | — | — | — / — | 325 |
| [Kinetra#598](https://github.com/SMB-M87/Kinetra/issues/598) | v0.3.0 | $22.25 | $16.40 | $2.21 | $3.63 | — | 0 / 0 | 312 |
| [Kinetra#580](https://github.com/SMB-M87/Kinetra/issues/580) | v0.3.0 | $22.05 | $22.05 | — | — | — | — / — | 330 |
| [Kinetra-Lab#1213](https://github.com/SMB-M87/Kinetra-Lab/issues/1213) | v0.3.0 | $21.98 | $21.98 | — | — | — | — / — | 239 |
| [Kinetra-Lab#1392](https://github.com/SMB-M87/Kinetra-Lab/issues/1392) | no milestone | $21.88 | $21.88 | — | — | $0.00 | — / — | 316 |
| [Kinetra-Lab#1447](https://github.com/SMB-M87/Kinetra-Lab/issues/1447) | no milestone | $21.81 | $21.81 | — | — | — | — / — | 118 |
| [Kinetra-Lab#1218](https://github.com/SMB-M87/Kinetra-Lab/issues/1218) | no milestone | $21.75 | $21.75 | — | — | — | — / — | 188 |
| [Kinetra-Lab#1226](https://github.com/SMB-M87/Kinetra-Lab/issues/1226) | v0.3.0 | $21.67 | $21.67 | — | — | — | — / — | 284 |
| [Kinetra-Lab#1756](https://github.com/SMB-M87/Kinetra-Lab/issues/1756) | v0.3.0 | $21.47 | $21.47 | — | — | — | — / — | 140 |
| [Kinetra-Lab#1049](https://github.com/SMB-M87/Kinetra-Lab/issues/1049) | v0.3.0 | $21.45 | $21.45 | — | — | — | — / — | 291 |
| [Kinetra-Lab#1360](https://github.com/SMB-M87/Kinetra-Lab/issues/1360) | v0.3.0 | $21.43 | $15.50 | $0.44 | $5.49 | — | 2 / 5 | 314 |
| [Kinetra-Lab#1338](https://github.com/SMB-M87/Kinetra-Lab/issues/1338) | no milestone | $21.39 | $21.39 | — | — | — | — / — | 195 |
| [Kinetra#470](https://github.com/SMB-M87/Kinetra/issues/470) | v0.3.0 | $21.23 | $17.26 | $1.99 | $1.97 | — | 0 / 0 | 319 |
| [Kinetra#717](https://github.com/SMB-M87/Kinetra/issues/717) | no milestone | $21.08 | $21.08 | — | — | — | — / — | 313 |
| [Kinetra-Lab#1034](https://github.com/SMB-M87/Kinetra-Lab/issues/1034) | v0.3.0 | $21.06 | $21.06 | — | — | — | — / — | 276 |
| [Kinetra-Lab#1608](https://github.com/SMB-M87/Kinetra-Lab/issues/1608) | v0.3.0 | $20.74 | $20.74 | — | — | — | — / — | 183 |
| [Kinetra-Lab#1415](https://github.com/SMB-M87/Kinetra-Lab/issues/1415) | v0.3.0 | $20.71 | $20.71 | — | — | — | — / — | 200 |
| [Kinetra#712](https://github.com/SMB-M87/Kinetra/issues/712) | no milestone | $20.49 | $15.66 | — | $4.83 | — | — / 4 | 300 |
| [Kinetra#585](https://github.com/SMB-M87/Kinetra/issues/585) | no milestone | $20.47 | $20.47 | — | $0.00 | — | — / 0 | 295 |
| [Kinetra#786](https://github.com/SMB-M87/Kinetra/issues/786) | no milestone | $20.42 | $20.42 | — | — | — | — / — | 323 |
| [Kinetra-Lab#1161](https://github.com/SMB-M87/Kinetra-Lab/issues/1161) | no milestone | $20.36 | $20.36 | — | — | — | — / — | 217 |
| [Kinetra-Lab#1635](https://github.com/SMB-M87/Kinetra-Lab/issues/1635) | no milestone | $20.16 | $13.93 | — | $6.23 | — | — / 2 | 334 |
| [Kinetra-Lab#481](https://github.com/SMB-M87/Kinetra-Lab/issues/481) | v0.3.0 | $20.12 | $20.12 | — | — | $0.00 | — / — | 248 |
| [Kinetra#688](https://github.com/SMB-M87/Kinetra/issues/688) | no milestone | $20.01 | $15.60 | — | $4.41 | — | — / 3 | 267 |
| [Kinetra-Lab#1661](https://github.com/SMB-M87/Kinetra-Lab/issues/1661) | no milestone | $19.64 | $19.64 | — | — | — | — / — | 122 |
| [Kinetra-Lab#909](https://github.com/SMB-M87/Kinetra-Lab/issues/909) | no milestone | $19.59 | $19.59 | — | — | — | — / — | 267 |
| [Kinetra-Lab#1314](https://github.com/SMB-M87/Kinetra-Lab/issues/1314) | v0.3.0 | $19.44 | $18.82 | — | $0.61 | — | — / 0 | 254 |
| [Kinetra#773](https://github.com/SMB-M87/Kinetra/issues/773) | v0.3.0 | $19.43 | $14.49 | — | $4.94 | — | — / 4 | 340 |
| [Kinetra-Lab#262](https://github.com/SMB-M87/Kinetra-Lab/issues/262) | v0.3.0 | $19.30 | $19.30 | — | — | — | — / — | 288 |
| [Kinetra#738](https://github.com/SMB-M87/Kinetra/issues/738) | v0.3.0 | $19.27 | $10.11 | — | $9.16 | — | — / 5 | 326 |
| [Kinetra-Lab#1157](https://github.com/SMB-M87/Kinetra-Lab/issues/1157) | no milestone | $19.11 | $8.98 | $5.23 | $4.91 | — | 0 / 0 | 237 |
| [Kinetra-Lab#1260](https://github.com/SMB-M87/Kinetra-Lab/issues/1260) | no milestone | $19.09 | $18.64 | — | $0.45 | — | — / 0 | 264 |
| [Kinetra-Lab#1463](https://github.com/SMB-M87/Kinetra-Lab/issues/1463) | no milestone | $19.02 | $19.02 | — | — | — | — / — | 261 |
| [Kinetra-Lab#1589](https://github.com/SMB-M87/Kinetra-Lab/issues/1589) | v0.3.0 | $18.99 | $18.99 | — | — | — | — / — | 190 |
| [Kinetra-Lab#1324](https://github.com/SMB-M87/Kinetra-Lab/issues/1324) | v0.3.0 | $18.99 | $18.99 | — | — | — | — / — | 233 |
| [Kinetra#542](https://github.com/SMB-M87/Kinetra/issues/542) | v0.3.0 | $18.68 | $18.68 | — | — | — | — / — | 231 |
| [Kinetra-Lab#1040](https://github.com/SMB-M87/Kinetra-Lab/issues/1040) | v0.3.0 | $18.65 | $13.41 | $3.12 | $2.13 | — | 0 / 1 | 188 |
| [Kinetra#671](https://github.com/SMB-M87/Kinetra/issues/671) | v0.3.0 | $18.41 | $18.41 | — | — | — | — / — | 115 |
| [Kinetra#793](https://github.com/SMB-M87/Kinetra/issues/793) | no milestone | $18.15 | $13.65 | — | $4.50 | — | — / 2 | 297 |
| [Kinetra-Lab#1749](https://github.com/SMB-M87/Kinetra-Lab/issues/1749) | v0.3.0 | $18.00 | $18.00 | — | — | — | — / — | 208 |
| [Kinetra-Lab#995](https://github.com/SMB-M87/Kinetra-Lab/issues/995) | no milestone | $17.88 | $17.88 | — | — | — | — / — | 225 |
| [Kinetra-Lab#1379](https://github.com/SMB-M87/Kinetra-Lab/issues/1379) | v0.3.0 | $17.57 | $12.57 | — | $5.00 | — | — / 2 | 264 |
| [Kinetra-Lab#1424](https://github.com/SMB-M87/Kinetra-Lab/issues/1424) | v0.3.0 | $17.33 | $11.87 | — | $5.46 | — | — / 0 | 234 |
| [Kinetra-Lab#892](https://github.com/SMB-M87/Kinetra-Lab/issues/892) | no milestone | $16.93 | $16.93 | — | — | — | — / — | 198 |
| [Kinetra-Lab#1325](https://github.com/SMB-M87/Kinetra-Lab/issues/1325) | v0.3.0 | $16.90 | $10.32 | — | $6.58 | — | — / 0 | 206 |
| [Kinetra-Lab#1345](https://github.com/SMB-M87/Kinetra-Lab/issues/1345) | no milestone | $16.67 | — | — | $16.67 | — | — / 8 | 311 |
| [Kinetra#472](https://github.com/SMB-M87/Kinetra/issues/472) | no milestone | $16.65 | $10.77 | $3.74 | $2.13 | — | 0 / 0 | 177 |
| [Kinetra-Lab#896](https://github.com/SMB-M87/Kinetra-Lab/issues/896) | no milestone | $16.50 | $16.50 | — | — | — | — / — | 205 |
| [Kinetra-Lab#1018](https://github.com/SMB-M87/Kinetra-Lab/issues/1018) | no milestone | $16.33 | $16.33 | — | — | — | — / — | 163 |
| [Kinetra-Lab#1173](https://github.com/SMB-M87/Kinetra-Lab/issues/1173) | v0.3.0 | $16.32 | $16.32 | — | — | — | — / — | 136 |
| [Kinetra-Lab#1420](https://github.com/SMB-M87/Kinetra-Lab/issues/1420) | no milestone | $16.15 | $11.60 | — | $4.55 | — | — / 3 | 310 |
| [Kinetra#677](https://github.com/SMB-M87/Kinetra/issues/677) | no milestone | $15.74 | $11.88 | — | $3.86 | — | — / 1 | 264 |
| [Kinetra-Lab#779](https://github.com/SMB-M87/Kinetra-Lab/issues/779) | no milestone | $15.68 | $15.68 | — | — | — | — / — | 180 |
| [Kinetra#790](https://github.com/SMB-M87/Kinetra/issues/790) | no milestone | $15.68 | $15.68 | — | — | — | — / — | 210 |
| [Kinetra-Lab#1545](https://github.com/SMB-M87/Kinetra-Lab/issues/1545) | no milestone | $15.65 | $9.71 | — | $5.94 | — | — / 2 | 222 |
| [Kinetra-Lab#1331](https://github.com/SMB-M87/Kinetra-Lab/issues/1331) | v0.3.0 | $15.61 | $15.61 | — | — | — | — / — | 181 |
| [Kinetra-Lab#1389](https://github.com/SMB-M87/Kinetra-Lab/issues/1389) | v0.3.0 | $15.50 | $10.66 | — | $4.84 | — | — / 1 | 256 |
| [Kinetra-Lab#1312](https://github.com/SMB-M87/Kinetra-Lab/issues/1312) | no milestone | $15.48 | $15.48 | — | — | — | — / — | 188 |
| [Kinetra-Lab#1363](https://github.com/SMB-M87/Kinetra-Lab/issues/1363) | no milestone | $15.24 | $15.24 | — | — | — | — / — | 180 |
| [Kinetra#447](https://github.com/SMB-M87/Kinetra/issues/447) | v0.3.0 | $15.10 | $15.10 | — | — | $0.00 | — / — | 233 |
| [Kinetra#950](https://github.com/SMB-M87/Kinetra/issues/950) | no milestone | $15.08 | $15.08 | — | — | — | — / — | 241 |
| [Kinetra-Lab#883](https://github.com/SMB-M87/Kinetra-Lab/issues/883) | v0.3.0 | $14.98 | $14.98 | — | — | — | — / — | 186 |
| [Kinetra#817](https://github.com/SMB-M87/Kinetra/issues/817) | no milestone | $14.92 | — | — | — | $14.92 | — / — | 138 |
| [Kinetra-Lab#1317](https://github.com/SMB-M87/Kinetra-Lab/issues/1317) | no milestone | $14.88 | $14.88 | — | — | — | — / — | 75 |
| [Kinetra-Lab#1665](https://github.com/SMB-M87/Kinetra-Lab/issues/1665) | no milestone | $14.88 | $13.96 | — | $0.92 | — | — / 0 | 134 |
| [Kinetra#285](https://github.com/SMB-M87/Kinetra/issues/285) | no milestone | $14.87 | $12.77 | — | — | $2.11 | — / — | 224 |
| [Kinetra#526](https://github.com/SMB-M87/Kinetra/issues/526) | v0.3.0 | $14.86 | $14.86 | — | — | — | — / — | 175 |
| [Kinetra#365](https://github.com/SMB-M87/Kinetra/issues/365) | no milestone | $14.85 | $14.85 | — | — | — | — / — | 196 |
| [Kinetra-Lab#1706](https://github.com/SMB-M87/Kinetra-Lab/issues/1706) | no milestone | $14.80 | $14.80 | — | — | — | — / — | 164 |
| [Kinetra-Lab#1558](https://github.com/SMB-M87/Kinetra-Lab/issues/1558) | no milestone | $14.78 | $14.78 | — | — | — | — / — | 198 |
| [Kinetra-Lab#1410](https://github.com/SMB-M87/Kinetra-Lab/issues/1410) | no milestone | $14.73 | $7.80 | — | $6.93 | — | — / 3 | 208 |
| [Kinetra#811](https://github.com/SMB-M87/Kinetra/issues/811) | v0.3.0 | $14.63 | — | — | — | $14.63 | — / — | 119 |
| [Kinetra-Lab#998](https://github.com/SMB-M87/Kinetra-Lab/issues/998) | no milestone | $14.53 | $14.53 | — | — | — | — / — | 146 |
| [Kinetra-Lab#1738](https://github.com/SMB-M87/Kinetra-Lab/issues/1738) | no milestone | $14.43 | $14.43 | — | — | — | — / — | 145 |
| [Kinetra-Lab#1010](https://github.com/SMB-M87/Kinetra-Lab/issues/1010) | no milestone | $14.38 | $14.38 | — | — | — | — / — | 145 |
| [Kinetra-Lab#748](https://github.com/SMB-M87/Kinetra-Lab/issues/748) | no milestone | $14.36 | $14.36 | — | — | — | — / — | 175 |
| [Kinetra#936](https://github.com/SMB-M87/Kinetra/issues/936) | no milestone | $14.31 | $14.31 | — | — | — | — / — | 215 |
| [Kinetra-Lab#1744](https://github.com/SMB-M87/Kinetra-Lab/issues/1744) | no milestone | $14.26 | $14.26 | — | — | — | — / — | 105 |
| [Kinetra-Lab#1300](https://github.com/SMB-M87/Kinetra-Lab/issues/1300) | v0.3.0 | $14.25 | $3.24 | — | — | $11.01 | — / — | 157 |
| [Kinetra#873](https://github.com/SMB-M87/Kinetra/issues/873) | no milestone | $14.25 | $14.25 | — | — | — | — / — | 223 |
| [Kinetra-Lab#1655](https://github.com/SMB-M87/Kinetra-Lab/issues/1655) | no milestone | $14.21 | $11.69 | — | $2.52 | — | — / 4 | 167 |
| [Kinetra-Lab#1217](https://github.com/SMB-M87/Kinetra-Lab/issues/1217) | v0.3.0 | $14.18 | $14.18 | — | — | — | — / — | 109 |
| [Kinetra#455](https://github.com/SMB-M87/Kinetra/issues/455) | no milestone | $14.16 | $8.30 | $1.69 | $4.16 | — | 0 / 0 | 228 |
| [Kinetra-Lab#782](https://github.com/SMB-M87/Kinetra-Lab/issues/782) | no milestone | $14.09 | $14.09 | — | — | — | — / — | 184 |
| [Kinetra-Lab#888](https://github.com/SMB-M87/Kinetra-Lab/issues/888) | v0.3.0 | $14.07 | $14.07 | — | — | — | — / — | 161 |
| [Kinetra#794](https://github.com/SMB-M87/Kinetra/issues/794) | v0.3.0 | $14.04 | $9.87 | — | $4.17 | — | — / 5 | 267 |
| [Kinetra-Lab#1604](https://github.com/SMB-M87/Kinetra-Lab/issues/1604) | no milestone | $13.86 | $13.86 | — | — | — | — / — | 103 |
| [Kinetra-Lab#986](https://github.com/SMB-M87/Kinetra-Lab/issues/986) | v0.3.0 | $13.70 | $13.70 | — | — | — | — / — | 126 |
| [Kinetra#640](https://github.com/SMB-M87/Kinetra/issues/640) | v0.3.0 | $13.67 | $13.67 | — | — | — | — / — | 138 |
| [Kinetra-Lab#1649](https://github.com/SMB-M87/Kinetra-Lab/issues/1649) | no milestone | $13.56 | $8.27 | — | $5.29 | — | — / 0 | 172 |
| [Kinetra-Lab#1329](https://github.com/SMB-M87/Kinetra-Lab/issues/1329) | v0.3.0 | $13.51 | $13.51 | — | — | — | — / — | 143 |
| [Kinetra-Lab#914](https://github.com/SMB-M87/Kinetra-Lab/issues/914) | no milestone | $13.49 | $13.49 | — | — | — | — / — | 202 |
| [Kinetra#777](https://github.com/SMB-M87/Kinetra/issues/777) | v0.3.0 | $13.44 | $8.75 | — | $4.69 | — | — / 3 | 206 |
| [Kinetra-Lab#1367](https://github.com/SMB-M87/Kinetra-Lab/issues/1367) | no milestone | $13.32 | $8.14 | $1.62 | $3.56 | — | 2 / 2 | 173 |
| [Kinetra-Lab#1676](https://github.com/SMB-M87/Kinetra-Lab/issues/1676) | no milestone | $13.23 | $12.57 | — | $0.66 | — | — / 0 | 192 |
| [Kinetra-Lab#1176](https://github.com/SMB-M87/Kinetra-Lab/issues/1176) | v0.3.0 | $13.17 | $10.43 | $1.50 | $1.24 | — | 0 / 0 | 178 |
| [Kinetra#354](https://github.com/SMB-M87/Kinetra/issues/354) | v0.3.0 | $13.12 | $13.12 | — | — | — | — / — | 195 |
| [Kinetra#789](https://github.com/SMB-M87/Kinetra/issues/789) | v0.3.0 | $13.12 | $9.05 | — | $4.07 | — | — / 1 | 188 |
| [Kinetra-Lab#958](https://github.com/SMB-M87/Kinetra-Lab/issues/958) | no milestone | $13.12 | $13.12 | — | — | — | — / — | 156 |
| [Kinetra-Lab#1452](https://github.com/SMB-M87/Kinetra-Lab/issues/1452) | no milestone | $13.11 | $13.11 | — | — | — | — / — | 200 |
| [Kinetra-Lab#1578](https://github.com/SMB-M87/Kinetra-Lab/issues/1578) | no milestone | $13.04 | $8.36 | — | $4.68 | — | — / 2 | 160 |
| [Kinetra#895](https://github.com/SMB-M87/Kinetra/issues/895) | no milestone | $13.02 | $9.71 | — | $3.31 | — | — / 4 | 227 |
| [Kinetra-Lab#797](https://github.com/SMB-M87/Kinetra-Lab/issues/797) | no milestone | $12.96 | $12.96 | — | — | — | — / — | 174 |
| [Kinetra-Lab#1568](https://github.com/SMB-M87/Kinetra-Lab/issues/1568) | no milestone | $12.94 | $12.94 | — | — | — | — / — | 116 |
| [Kinetra-Lab#1468](https://github.com/SMB-M87/Kinetra-Lab/issues/1468) | no milestone | $12.90 | $12.90 | — | — | — | — / — | 182 |
| [Kinetra-Lab#807](https://github.com/SMB-M87/Kinetra-Lab/issues/807) | no milestone | $12.87 | $12.87 | — | — | — | — / — | 159 |
| [Kinetra-Lab#1419](https://github.com/SMB-M87/Kinetra-Lab/issues/1419) | no milestone | $12.79 | $8.83 | — | $3.96 | — | — / 3 | 197 |
| [Kinetra-Lab#1694](https://github.com/SMB-M87/Kinetra-Lab/issues/1694) | no milestone | $12.60 | $12.60 | — | — | — | — / — | 129 |
| [Kinetra-Lab#771](https://github.com/SMB-M87/Kinetra-Lab/issues/771) | no milestone | $12.57 | $12.57 | — | — | — | — / — | 176 |
| [Kinetra#420](https://github.com/SMB-M87/Kinetra/issues/420) | v0.3.0 | $12.54 | $8.41 | — | — | $4.13 | — / — | 106 |
| [Kinetra-Lab#1441](https://github.com/SMB-M87/Kinetra-Lab/issues/1441) | v0.3.0 | $12.53 | — | — | — | $12.53 | — / — | 148 |
| [Kinetra#863](https://github.com/SMB-M87/Kinetra/issues/863) | no milestone | $12.48 | $12.48 | — | — | — | — / — | 197 |
| [Kinetra-Lab#1330](https://github.com/SMB-M87/Kinetra-Lab/issues/1330) | v0.3.0 | $12.40 | $12.40 | — | — | — | — / — | 55 |
| [Kinetra#797](https://github.com/SMB-M87/Kinetra/issues/797) | no milestone | $12.35 | $9.38 | — | $2.97 | — | — / 4 | 199 |
| [Kinetra-Lab#1313](https://github.com/SMB-M87/Kinetra-Lab/issues/1313) | v0.3.0 | $12.15 | $12.15 | — | — | — | — / — | 197 |
| [Kinetra#706](https://github.com/SMB-M87/Kinetra/issues/706) | v0.3.0 | $12.00 | $6.29 | — | $5.71 | — | — / 4 | 208 |
| [Kinetra-Lab#1518](https://github.com/SMB-M87/Kinetra-Lab/issues/1518) | no milestone | $11.97 | $11.97 | — | — | — | — / — | 187 |
| [Kinetra#606](https://github.com/SMB-M87/Kinetra/issues/606) | v0.3.0 | $11.94 | $11.94 | — | — | — | — / — | 119 |
| [Kinetra-Lab#1501](https://github.com/SMB-M87/Kinetra-Lab/issues/1501) | no milestone | $11.94 | $11.94 | — | — | — | — / — | 115 |
| [Kinetra-Lab#1588](https://github.com/SMB-M87/Kinetra-Lab/issues/1588) | no milestone | $11.84 | $8.36 | — | $3.48 | — | — / 1 | 145 |
| [Kinetra-Lab#1571](https://github.com/SMB-M87/Kinetra-Lab/issues/1571) | no milestone | $11.74 | $11.74 | — | — | — | — / — | 154 |
| [Kinetra-Lab#1376](https://github.com/SMB-M87/Kinetra-Lab/issues/1376) | no milestone | $11.66 | — | — | $11.66 | — | — / 8 | 222 |
| [Kinetra-Lab#1422](https://github.com/SMB-M87/Kinetra-Lab/issues/1422) | no milestone | $11.57 | $11.57 | — | — | — | — / — | 129 |
| [Kinetra-Lab#1139](https://github.com/SMB-M87/Kinetra-Lab/issues/1139) | v0.3.0 | $11.55 | $8.58 | $2.11 | $0.86 | — | 0 / 0 | 144 |
| [Kinetra-Lab#1580](https://github.com/SMB-M87/Kinetra-Lab/issues/1580) | no milestone | $11.46 | $8.47 | — | $2.99 | — | — / 2 | 123 |
| [Kinetra-Lab#1291](https://github.com/SMB-M87/Kinetra-Lab/issues/1291) | v0.3.0 | $11.32 | $5.01 | — | $6.31 | — | — / 2 | 131 |
| [Kinetra#602](https://github.com/SMB-M87/Kinetra/issues/602) | v0.3.0 | $11.32 | $7.74 | $1.49 | $2.09 | — | 0 / 0 | 140 |
| [Kinetra#613](https://github.com/SMB-M87/Kinetra/issues/613) | v0.3.0 | $11.25 | $11.25 | — | — | — | — / — | 139 |
| [Kinetra#592](https://github.com/SMB-M87/Kinetra/issues/592) | no milestone | $11.24 | $8.62 | $1.38 | $1.24 | — | 0 / 0 | 206 |
| [Kinetra#483](https://github.com/SMB-M87/Kinetra/issues/483) | no milestone | $11.24 | $11.24 | — | — | — | — / — | 159 |
| [Kinetra-Lab#1593](https://github.com/SMB-M87/Kinetra-Lab/issues/1593) | no milestone | $11.18 | $11.18 | — | — | — | — / — | 156 |
| [Kinetra-Lab#1487](https://github.com/SMB-M87/Kinetra-Lab/issues/1487) | v0.3.0 | $11.17 | $5.89 | — | $5.28 | — | — / 3 | 138 |
| [Kinetra-Lab#1254](https://github.com/SMB-M87/Kinetra-Lab/issues/1254) | no milestone | $11.13 | $10.57 | — | $0.57 | — | — / 0 | 121 |
| [Kinetra-Lab#913](https://github.com/SMB-M87/Kinetra-Lab/issues/913) | no milestone | $11.05 | $11.05 | — | — | — | — / — | 99 |
| [Kinetra-Lab#979](https://github.com/SMB-M87/Kinetra-Lab/issues/979) | v0.3.0 | $11.02 | $11.02 | — | — | — | — / — | 112 |
| [Kinetra-Lab#965](https://github.com/SMB-M87/Kinetra-Lab/issues/965) | no milestone | $10.93 | $10.93 | — | — | — | — / — | 134 |
| [Kinetra-Lab#1531](https://github.com/SMB-M87/Kinetra-Lab/issues/1531) | no milestone | $10.89 | $10.89 | — | — | — | — / — | 106 |
| [Kinetra-Lab#898](https://github.com/SMB-M87/Kinetra-Lab/issues/898) | no milestone | $10.87 | $10.87 | — | — | — | — / — | 152 |
| [Kinetra-Lab#1767](https://github.com/SMB-M87/Kinetra-Lab/issues/1767) | no milestone | $10.85 | $10.85 | — | — | — | — / — | 117 |
| [Kinetra-Lab#984](https://github.com/SMB-M87/Kinetra-Lab/issues/984) | v0.3.0 | $10.76 | $10.76 | — | — | — | — / — | 98 |
| [Kinetra-Lab#805](https://github.com/SMB-M87/Kinetra-Lab/issues/805) | no milestone | $10.76 | $10.76 | — | — | — | — / — | 129 |
| [Kinetra#929](https://github.com/SMB-M87/Kinetra/issues/929) | no milestone | $10.75 | $10.02 | — | $0.73 | — | — / 0 | 224 |
| [Kinetra#888](https://github.com/SMB-M87/Kinetra/issues/888) | no milestone | $10.74 | $7.71 | — | $3.03 | — | — / 1 | 164 |
| [Kinetra#464](https://github.com/SMB-M87/Kinetra/issues/464) | no milestone | $10.71 | $7.10 | $1.47 | $2.14 | — | 0 / 2 | 139 |
| [Kinetra-Lab#1502](https://github.com/SMB-M87/Kinetra-Lab/issues/1502) | v0.3.0 | $10.71 | $10.71 | — | — | — | — / — | 99 |
| [Kinetra#959](https://github.com/SMB-M87/Kinetra/issues/959) | no milestone | $10.66 | $10.66 | — | — | — | — / — | 178 |
| [Kinetra-Lab#976](https://github.com/SMB-M87/Kinetra-Lab/issues/976) | v0.3.0 | $10.59 | $10.59 | — | — | — | — / — | 103 |
| [Kinetra-Lab#838](https://github.com/SMB-M87/Kinetra-Lab/issues/838) | v0.3.0 | $10.58 | $10.58 | — | — | — | — / — | 150 |
| [Kinetra#880](https://github.com/SMB-M87/Kinetra/issues/880) | no milestone | $10.55 | $10.55 | — | — | — | — / — | 209 |
| [Kinetra-Lab#1547](https://github.com/SMB-M87/Kinetra-Lab/issues/1547) | no milestone | $10.54 | $10.54 | — | — | — | — / — | 67 |
| [Kinetra-Lab#1061](https://github.com/SMB-M87/Kinetra-Lab/issues/1061) | v0.3.0 | $10.51 | $8.12 | — | $2.39 | — | — / 2 | 115 |
| [Kinetra#480](https://github.com/SMB-M87/Kinetra/issues/480) | v0.3.0 | $10.46 | $8.03 | — | $2.43 | — | — / 3 | 166 |
| [Kinetra-Lab#905](https://github.com/SMB-M87/Kinetra-Lab/issues/905) | no milestone | $10.44 | $10.44 | — | — | — | — / — | 143 |
| [Kinetra-Lab#1470](https://github.com/SMB-M87/Kinetra-Lab/issues/1470) | no milestone | $10.40 | $10.40 | — | — | — | — / — | 130 |
| [Kinetra-Lab#1055](https://github.com/SMB-M87/Kinetra-Lab/issues/1055) | v0.3.0 | $10.38 | $10.38 | — | — | — | — / — | 87 |
| [Kinetra-Lab#1065](https://github.com/SMB-M87/Kinetra-Lab/issues/1065) | v0.3.0 | $10.18 | $5.15 | $1.82 | $3.21 | — | 0 / 2 | 96 |
| [Kinetra-Lab#1584](https://github.com/SMB-M87/Kinetra-Lab/issues/1584) | no milestone | $10.10 | $10.10 | — | — | — | — / — | 151 |
| [Kinetra-Lab#1542](https://github.com/SMB-M87/Kinetra-Lab/issues/1542) | v0.3.0 | $10.06 | — | — | $10.06 | — | — / 6 | 223 |
| [Kinetra-Lab#1674](https://github.com/SMB-M87/Kinetra-Lab/issues/1674) | no milestone | $10.03 | $10.03 | — | — | — | — / — | 100 |
| [Kinetra-Lab#900](https://github.com/SMB-M87/Kinetra-Lab/issues/900) | no milestone | $9.98 | $9.98 | — | — | — | — / — | 145 |
| [Kinetra-Lab#1679](https://github.com/SMB-M87/Kinetra-Lab/issues/1679) | no milestone | $9.95 | $9.95 | — | — | — | — / — | 131 |
| [Kinetra#407](https://github.com/SMB-M87/Kinetra/issues/407) | no milestone | $9.93 | $9.93 | — | — | — | — / — | 110 |
| [Kinetra-Lab#775](https://github.com/SMB-M87/Kinetra-Lab/issues/775) | v0.3.0 | $9.92 | $9.92 | — | — | — | — / — | 134 |
| [Kinetra-Lab#1773](https://github.com/SMB-M87/Kinetra-Lab/issues/1773) | no milestone | $9.89 | $9.89 | — | — | — | — / — | 139 |
| [Kinetra-Lab#1666](https://github.com/SMB-M87/Kinetra-Lab/issues/1666) | no milestone | $9.86 | $8.22 | $1.16 | $0.48 | — | 1 / 0 | 89 |
| [Kinetra-Lab#832](https://github.com/SMB-M87/Kinetra-Lab/issues/832) | no milestone | $9.72 | $9.72 | — | — | — | — / — | 110 |
| [Kinetra-Lab#803](https://github.com/SMB-M87/Kinetra-Lab/issues/803) | v0.3.0 | $9.70 | $9.70 | — | — | — | — / — | 118 |
| [Kinetra-Lab#1559](https://github.com/SMB-M87/Kinetra-Lab/issues/1559) | no milestone | $9.65 | $7.57 | — | $2.08 | — | — / 0 | 135 |
| [Kinetra-Lab#788](https://github.com/SMB-M87/Kinetra-Lab/issues/788) | no milestone | $9.49 | $9.49 | — | — | — | — / — | 139 |
| [Kinetra#845](https://github.com/SMB-M87/Kinetra/issues/845) | no milestone | $9.48 | — | — | $9.48 | — | — / 7 | 220 |
| [Kinetra-Lab#929](https://github.com/SMB-M87/Kinetra-Lab/issues/929) | v0.3.0 | $9.31 | $9.31 | — | — | — | — / — | 123 |
| [Kinetra#398](https://github.com/SMB-M87/Kinetra/issues/398) | no milestone | $9.30 | $9.30 | — | — | — | — / — | 142 |
| [Kinetra-Lab#778](https://github.com/SMB-M87/Kinetra-Lab/issues/778) | v0.3.0 | $9.29 | $9.29 | — | — | — | — / — | 105 |
| [Kinetra#699](https://github.com/SMB-M87/Kinetra/issues/699) | no milestone | $9.26 | $8.51 | — | $0.75 | — | — / 0 | 93 |
| [Kinetra#678](https://github.com/SMB-M87/Kinetra/issues/678) | v0.3.0 | $9.23 | $9.23 | — | — | — | — / — | 72 |
| [Kinetra#835](https://github.com/SMB-M87/Kinetra/issues/835) | v0.3.0 | $9.14 | $8.39 | — | $0.75 | — | — / 0 | 80 |
| [Kinetra-Lab#1718](https://github.com/SMB-M87/Kinetra-Lab/issues/1718) | no milestone | $9.08 | $9.08 | — | — | — | — / — | 92 |
| [Kinetra-Lab#795](https://github.com/SMB-M87/Kinetra-Lab/issues/795) | no milestone | $9.05 | $9.05 | — | — | — | — / — | 122 |
| [Kinetra#403](https://github.com/SMB-M87/Kinetra/issues/403) | v0.3.0 | $9.02 | $6.55 | — | — | $2.47 | — / — | 186 |
| [Kinetra-Lab#916](https://github.com/SMB-M87/Kinetra-Lab/issues/916) | v0.3.0 | $9.01 | $9.01 | — | — | — | — / — | 107 |
| [Kinetra-Lab#825](https://github.com/SMB-M87/Kinetra-Lab/issues/825) | no milestone | $9.01 | $9.01 | — | — | — | — / — | 110 |
| [Kinetra-Lab#1548](https://github.com/SMB-M87/Kinetra-Lab/issues/1548) | no milestone | $8.91 | — | — | $8.91 | — | — / 7 | 160 |
| [Kinetra-Lab#809](https://github.com/SMB-M87/Kinetra-Lab/issues/809) | v0.3.0 | $8.91 | $8.91 | — | — | — | — / — | 96 |
| [Kinetra-Lab#1261](https://github.com/SMB-M87/Kinetra-Lab/issues/1261) | v0.3.0 | $8.90 | $8.90 | — | — | — | — / — | 130 |
| [Kinetra-Lab#1308](https://github.com/SMB-M87/Kinetra-Lab/issues/1308) | v0.3.0 | $8.89 | $8.89 | — | — | — | — / — | 99 |
| [Kinetra-Lab#1448](https://github.com/SMB-M87/Kinetra-Lab/issues/1448) | v0.3.0 | $8.89 | — | — | $8.89 | — | — / 0 | 143 |
| [Kinetra-Lab#808](https://github.com/SMB-M87/Kinetra-Lab/issues/808) | v0.3.0 | $8.81 | $8.81 | — | — | — | — / — | 109 |
| [Kinetra#594](https://github.com/SMB-M87/Kinetra/issues/594) | no milestone | $8.79 | $6.41 | $1.23 | $1.16 | — | 0 / 0 | 129 |
| [Kinetra-Lab#1532](https://github.com/SMB-M87/Kinetra-Lab/issues/1532) | no milestone | $8.68 | — | — | $8.68 | — | — / 2 | 157 |
| [Kinetra#338](https://github.com/SMB-M87/Kinetra/issues/338) | no milestone | $8.62 | $8.62 | — | — | — | — / — | 135 |
| [Kinetra-Lab#1481](https://github.com/SMB-M87/Kinetra-Lab/issues/1481) | no milestone | $8.62 | $8.62 | — | — | — | — / — | 119 |
| [Kinetra-Lab#1708](https://github.com/SMB-M87/Kinetra-Lab/issues/1708) | no milestone | $8.60 | $8.60 | — | — | — | — / — | 104 |
| [Kinetra#776](https://github.com/SMB-M87/Kinetra/issues/776) | v0.3.0 | $8.57 | $4.70 | — | $3.87 | — | — / 2 | 132 |
| [Kinetra-Lab#1236](https://github.com/SMB-M87/Kinetra-Lab/issues/1236) | v0.3.0 | $8.56 | $4.56 | $4.00 | — | — | 2 / — | 72 |
| [Kinetra-Lab#1652](https://github.com/SMB-M87/Kinetra-Lab/issues/1652) | no milestone | $8.53 | $7.93 | — | $0.60 | — | — / 0 | 81 |
| [Kinetra-Lab#1388](https://github.com/SMB-M87/Kinetra-Lab/issues/1388) | v0.3.0 | $8.48 | $8.48 | — | — | — | — / — | 90 |
| [Kinetra-Lab#1752](https://github.com/SMB-M87/Kinetra-Lab/issues/1752) | no milestone | $8.47 | $8.47 | — | — | — | — / — | 60 |
| [Kinetra-Lab#863](https://github.com/SMB-M87/Kinetra-Lab/issues/863) | no milestone | $8.44 | $8.44 | — | — | — | — / — | 235 |
| [Kinetra-Lab#869](https://github.com/SMB-M87/Kinetra-Lab/issues/869) | v0.3.0 | $8.39 | $8.39 | — | — | — | — / — | 91 |
| [Kinetra-Lab#1082](https://github.com/SMB-M87/Kinetra-Lab/issues/1082) | v0.3.0 | $8.35 | $8.35 | — | — | — | — / — | 124 |
| [Kinetra-Lab#1344](https://github.com/SMB-M87/Kinetra-Lab/issues/1344) | v0.3.0 | $8.34 | $6.34 | $1.39 | $0.62 | — | 0 / 0 | 92 |
| [Kinetra-Lab#1525](https://github.com/SMB-M87/Kinetra-Lab/issues/1525) | no milestone | $8.32 | — | — | $8.32 | — | — / 0 | 127 |
| [Kinetra-Lab#1742](https://github.com/SMB-M87/Kinetra-Lab/issues/1742) | v0.3.0 | $8.27 | $8.27 | — | — | — | — / — | 123 |
| [Kinetra-Lab#1190](https://github.com/SMB-M87/Kinetra-Lab/issues/1190) | v0.3.0 | $8.27 | $6.88 | $0.90 | $0.49 | — | 1 / 0 | 150 |
| [Kinetra-Lab#1617](https://github.com/SMB-M87/Kinetra-Lab/issues/1617) | no milestone | $8.21 | $8.21 | — | — | — | — / — | 92 |
| [Kinetra-Lab#1021](https://github.com/SMB-M87/Kinetra-Lab/issues/1021) | v0.3.0 | $8.20 | $4.96 | $1.80 | $1.44 | — | 3 / 2 | 100 |
| [Kinetra-Lab#493](https://github.com/SMB-M87/Kinetra-Lab/issues/493) | v0.3.0 | $8.18 | — | — | — | $8.18 | — / — | 40 |
| [Kinetra-Lab#816](https://github.com/SMB-M87/Kinetra-Lab/issues/816) | v0.3.0 | $8.17 | $8.17 | — | — | — | — / — | 96 |
| [Kinetra-Lab#1163](https://github.com/SMB-M87/Kinetra-Lab/issues/1163) | v0.3.0 | $8.14 | $4.89 | $1.55 | $1.70 | — | 0 / 0 | 68 |
| [Kinetra-Lab#1319](https://github.com/SMB-M87/Kinetra-Lab/issues/1319) | no milestone | $8.14 | $8.14 | — | — | — | — / — | 122 |
| [Kinetra-Lab#881](https://github.com/SMB-M87/Kinetra-Lab/issues/881) | v0.3.0 | $8.12 | $8.12 | — | — | — | — / — | 156 |
| [Kinetra-Lab#1774](https://github.com/SMB-M87/Kinetra-Lab/issues/1774) | no milestone | $8.12 | $8.12 | — | — | — | — / — | 119 |
| [Kinetra-Lab#1516](https://github.com/SMB-M87/Kinetra-Lab/issues/1516) | no milestone | $8.10 | $8.10 | — | — | — | — / — | 92 |
| [Kinetra#418](https://github.com/SMB-M87/Kinetra/issues/418) | no milestone | $8.04 | $8.04 | — | — | — | — / — | 89 |
| [Kinetra-Lab#1475](https://github.com/SMB-M87/Kinetra-Lab/issues/1475) | v0.3.0 | $7.95 | $7.95 | — | — | — | — / — | 108 |
| [Kinetra-Lab#972](https://github.com/SMB-M87/Kinetra-Lab/issues/972) | no milestone | $7.94 | $7.94 | — | — | — | — / — | 74 |
| [Kinetra#819](https://github.com/SMB-M87/Kinetra/issues/819) | no milestone | $7.93 | $7.93 | — | — | — | — / — | 138 |
| [Kinetra-Lab#1603](https://github.com/SMB-M87/Kinetra-Lab/issues/1603) | no milestone | $7.91 | $4.69 | — | $3.22 | — | — / 1 | 91 |
| [Kinetra-Lab#978](https://github.com/SMB-M87/Kinetra-Lab/issues/978) | v0.3.0 | $7.91 | $7.91 | — | — | — | — / — | 71 |
| [Kinetra#408](https://github.com/SMB-M87/Kinetra/issues/408) | no milestone | $7.91 | $7.91 | — | — | — | — / — | 96 |
| [Kinetra-Lab#1014](https://github.com/SMB-M87/Kinetra-Lab/issues/1014) | v0.3.0 | $7.88 | $4.26 | $1.47 | $2.15 | $0.00 | 2 / 0 | 87 |
| [Kinetra#608](https://github.com/SMB-M87/Kinetra/issues/608) | v0.3.0 | $7.85 | $5.18 | $1.29 | $1.37 | — | 0 / 0 | 75 |
| [Kinetra-Lab#783](https://github.com/SMB-M87/Kinetra-Lab/issues/783) | v0.3.0 | $7.84 | $7.84 | — | — | — | — / — | 85 |
| [Kinetra-Lab#1046](https://github.com/SMB-M87/Kinetra-Lab/issues/1046) | v0.3.0 | $7.82 | $3.51 | $2.42 | $1.89 | — | 0 / 0 | 93 |
| [Kinetra-Lab#1029](https://github.com/SMB-M87/Kinetra-Lab/issues/1029) | v0.3.0 | $7.80 | $5.74 | $1.17 | $0.89 | — | 0 / 0 | 92 |
| [Kinetra-Lab#1747](https://github.com/SMB-M87/Kinetra-Lab/issues/1747) | no milestone | $7.65 | $7.65 | — | — | — | — / — | 79 |
| [Kinetra-Lab#848](https://github.com/SMB-M87/Kinetra-Lab/issues/848) | v0.3.0 | $7.64 | $7.64 | — | — | — | — / — | 93 |
| [Kinetra#370](https://github.com/SMB-M87/Kinetra/issues/370) | v0.3.0 | $7.62 | $7.62 | — | — | — | — / — | 121 |
| [Kinetra#718](https://github.com/SMB-M87/Kinetra/issues/718) | no milestone | $7.57 | $7.57 | — | — | — | — / — | 116 |
| [Kinetra-Lab#1469](https://github.com/SMB-M87/Kinetra-Lab/issues/1469) | v0.3.0 | $7.57 | $7.57 | — | — | — | — / — | 82 |
| [Kinetra#341](https://github.com/SMB-M87/Kinetra/issues/341) | no milestone | $7.51 | $7.51 | — | — | — | — / — | 98 |
| [Kinetra-Lab#800](https://github.com/SMB-M87/Kinetra-Lab/issues/800) | no milestone | $7.51 | $7.51 | — | — | — | — / — | 89 |
| [Kinetra#775](https://github.com/SMB-M87/Kinetra/issues/775) | v0.3.0 | $7.47 | $3.76 | — | $3.71 | — | — / 3 | 105 |
| [Kinetra-Lab#985](https://github.com/SMB-M87/Kinetra-Lab/issues/985) | v0.3.0 | $7.42 | $7.42 | — | — | — | — / — | 123 |
| [Kinetra-Lab#1745](https://github.com/SMB-M87/Kinetra-Lab/issues/1745) | no milestone | $7.41 | $7.41 | — | — | — | — / — | 72 |
| [Kinetra-Lab#1059](https://github.com/SMB-M87/Kinetra-Lab/issues/1059) | v0.3.0 | $7.39 | $5.24 | — | $2.15 | — | — / 1 | 69 |
| [Kinetra-Lab#1135](https://github.com/SMB-M87/Kinetra-Lab/issues/1135) | v0.3.0 | $7.37 | $5.30 | $0.96 | $1.11 | — | 0 / 0 | 96 |
| [Kinetra-Lab#1582](https://github.com/SMB-M87/Kinetra-Lab/issues/1582) | v0.3.0 | $7.31 | $7.31 | — | — | — | — / — | 85 |
| [Kinetra-Lab#1028](https://github.com/SMB-M87/Kinetra-Lab/issues/1028) | no milestone | $7.31 | $5.19 | $0.80 | $1.33 | — | 2 / 3 | 84 |
| [Kinetra#905](https://github.com/SMB-M87/Kinetra/issues/905) | no milestone | $7.27 | $4.99 | $1.26 | $1.02 | — | 1 / 0 | 81 |
| [Kinetra-Lab#873](https://github.com/SMB-M87/Kinetra-Lab/issues/873) | no milestone | $7.26 | $7.26 | — | — | — | — / — | 97 |
| [Kinetra-Lab#787](https://github.com/SMB-M87/Kinetra-Lab/issues/787) | v0.3.0 | $7.22 | $7.22 | — | — | — | — / — | 69 |
| [Kinetra#720](https://github.com/SMB-M87/Kinetra/issues/720) | v0.3.0 | $7.19 | $7.19 | — | — | — | — / — | 95 |
| [Kinetra-Lab#1178](https://github.com/SMB-M87/Kinetra-Lab/issues/1178) | v0.3.0 | $7.17 | $3.93 | $1.42 | $1.82 | — | 0 / 1 | 64 |
| [Kinetra#351](https://github.com/SMB-M87/Kinetra/issues/351) | no milestone | $7.12 | $7.12 | — | — | — | — / — | 77 |
| [Kinetra-Lab#1391](https://github.com/SMB-M87/Kinetra-Lab/issues/1391) | v0.3.0 | $7.01 | $6.35 | — | $0.67 | — | — / 0 | 78 |
| [Kinetra#716](https://github.com/SMB-M87/Kinetra/issues/716) | v0.3.0 | $7.00 | $5.49 | — | $1.52 | — | — / 0 | 90 |
| [Kinetra-Lab#1560](https://github.com/SMB-M87/Kinetra-Lab/issues/1560) | no milestone | $7.00 | $7.00 | — | — | — | — / — | 42 |
| [Kinetra-Lab#904](https://github.com/SMB-M87/Kinetra-Lab/issues/904) | no milestone | $6.96 | $6.96 | — | — | — | — / — | 98 |
| [Kinetra#851](https://github.com/SMB-M87/Kinetra/issues/851) | v0.3.0 | $6.80 | $5.95 | — | $0.85 | — | — / 0 | 95 |
| [Kinetra-Lab#744](https://github.com/SMB-M87/Kinetra-Lab/issues/744) | v0.3.0 | $6.78 | $6.78 | — | — | — | — / — | 69 |
| [Kinetra#329](https://github.com/SMB-M87/Kinetra/issues/329) | no milestone | $6.74 | $6.74 | — | — | — | — / — | 100 |
| [Kinetra-Lab#1143](https://github.com/SMB-M87/Kinetra-Lab/issues/1143) | no milestone | $6.73 | $3.89 | $1.24 | $1.60 | — | 0 / 1 | 89 |
| [Kinetra-Lab#1064](https://github.com/SMB-M87/Kinetra-Lab/issues/1064) | no milestone | $6.73 | $6.73 | — | — | — | — / — | 86 |
| [Kinetra-Lab#1047](https://github.com/SMB-M87/Kinetra-Lab/issues/1047) | v0.3.0 | $6.72 | $5.27 | — | $1.45 | — | — / 5 | 37 |
| [Kinetra-Lab#1607](https://github.com/SMB-M87/Kinetra-Lab/issues/1607) | no milestone | $6.68 | $4.23 | $0.80 | $1.66 | — | 1 / 0 | 69 |
| [Kinetra-Lab#1153](https://github.com/SMB-M87/Kinetra-Lab/issues/1153) | v0.3.0 | $6.60 | $3.33 | $1.69 | $1.58 | — | 4 / 0 | 92 |
| [Kinetra#450](https://github.com/SMB-M87/Kinetra/issues/450) | v0.3.0 | $6.59 | $6.59 | — | — | — | — / — | 94 |
| [Kinetra-Lab#1466](https://github.com/SMB-M87/Kinetra-Lab/issues/1466) | v0.3.0 | $6.59 | $6.59 | — | — | — | — / — | 63 |
| [Kinetra-Lab#874](https://github.com/SMB-M87/Kinetra-Lab/issues/874) | no milestone | $6.55 | $6.55 | — | — | — | — / — | 122 |
| [Kinetra#319](https://github.com/SMB-M87/Kinetra/issues/319) | no milestone | $6.54 | $6.54 | — | — | — | — / — | 41 |
| [Kinetra#352](https://github.com/SMB-M87/Kinetra/issues/352) | v0.3.0 | $6.52 | $6.52 | — | — | — | — / — | 104 |
| [Kinetra#921](https://github.com/SMB-M87/Kinetra/issues/921) | no milestone | $6.52 | $4.00 | — | $2.52 | — | — / 1 | 98 |
| [Kinetra#346](https://github.com/SMB-M87/Kinetra/issues/346) | v0.3.0 | $6.50 | $6.50 | — | — | — | — / — | 99 |
| [Kinetra-Lab#975](https://github.com/SMB-M87/Kinetra-Lab/issues/975) | no milestone | $6.44 | $6.44 | — | — | — | — / — | 91 |
| [Kinetra-Lab#1758](https://github.com/SMB-M87/Kinetra-Lab/issues/1758) | no milestone | $6.42 | $6.42 | — | — | — | — / — | 60 |
| [Kinetra-Lab#1702](https://github.com/SMB-M87/Kinetra-Lab/issues/1702) | no milestone | $6.40 | $6.40 | — | — | — | — / — | 70 |
| [Kinetra-Lab#804](https://github.com/SMB-M87/Kinetra-Lab/issues/804) | no milestone | $6.38 | $6.38 | — | — | — | — / — | 59 |
| [Kinetra-Lab#1016](https://github.com/SMB-M87/Kinetra-Lab/issues/1016) | v0.3.0 | $6.34 | $6.34 | — | — | — | — / — | 79 |
| [Kinetra-Lab#877](https://github.com/SMB-M87/Kinetra-Lab/issues/877) | no milestone | $6.28 | $6.28 | — | — | — | — / — | 72 |
| [Kinetra-Lab#745](https://github.com/SMB-M87/Kinetra-Lab/issues/745) | no milestone | $6.27 | $6.27 | — | — | — | — / — | 64 |
| [Kinetra-Lab#878](https://github.com/SMB-M87/Kinetra-Lab/issues/878) | no milestone | $6.25 | $6.25 | — | — | — | — / — | 86 |
| [Kinetra#783](https://github.com/SMB-M87/Kinetra/issues/783) | v0.3.0 | $6.22 | $5.56 | — | $0.66 | — | — / 0 | 115 |
| [Kinetra-Lab#1310](https://github.com/SMB-M87/Kinetra-Lab/issues/1310) | v0.3.0 | $6.18 | $6.18 | — | — | — | — / — | 39 |
| [Kinetra-Lab#1546](https://github.com/SMB-M87/Kinetra-Lab/issues/1546) | no milestone | $6.18 | $6.18 | — | — | — | — / — | 70 |
| [Kinetra#886](https://github.com/SMB-M87/Kinetra/issues/886) | no milestone | $6.18 | $6.18 | — | — | — | — / — | 100 |
| [Kinetra#452](https://github.com/SMB-M87/Kinetra/issues/452) | v0.3.0 | $6.17 | $4.20 | $1.06 | $0.91 | — | 0 / 2 | 82 |
| [Kinetra-Lab#993](https://github.com/SMB-M87/Kinetra-Lab/issues/993) | v0.3.0 | $6.13 | $6.13 | — | — | — | — / — | 87 |
| [Kinetra-Lab#862](https://github.com/SMB-M87/Kinetra-Lab/issues/862) | no milestone | $6.11 | $6.11 | — | — | — | — / — | 110 |
| [Kinetra-Lab#1224](https://github.com/SMB-M87/Kinetra-Lab/issues/1224) | v0.3.0 | $6.11 | $6.11 | — | — | — | — / — | 70 |
| [Kinetra-Lab#982](https://github.com/SMB-M87/Kinetra-Lab/issues/982) | no milestone | $6.09 | $6.09 | — | — | — | — / — | 88 |
| [Kinetra#836](https://github.com/SMB-M87/Kinetra/issues/836) | no milestone | $6.09 | $6.09 | — | — | — | — / — | 132 |
| [Kinetra-Lab#959](https://github.com/SMB-M87/Kinetra-Lab/issues/959) | v0.3.0 | $6.06 | $6.06 | — | — | — | — / — | 68 |
| [Kinetra#813](https://github.com/SMB-M87/Kinetra/issues/813) | v0.3.0 | $6.05 | $6.05 | — | — | — | — / — | 111 |
| [Kinetra#818](https://github.com/SMB-M87/Kinetra/issues/818) | v0.3.0 | $6.02 | $6.02 | — | — | — | — / — | 57 |
| [Kinetra#324](https://github.com/SMB-M87/Kinetra/issues/324) | no milestone | $6.01 | $6.01 | — | — | — | — / — | 58 |
| [Kinetra#614](https://github.com/SMB-M87/Kinetra/issues/614) | v0.3.0 | $5.98 | $2.75 | $1.86 | $1.37 | — | 0 / 0 | 78 |
| [Kinetra-Lab#895](https://github.com/SMB-M87/Kinetra-Lab/issues/895) | no milestone | $5.97 | $5.97 | — | — | — | — / — | 112 |
| [Kinetra-Lab#880](https://github.com/SMB-M87/Kinetra-Lab/issues/880) | no milestone | $5.96 | $5.96 | — | — | — | — / — | 72 |
| [Kinetra#466](https://github.com/SMB-M87/Kinetra/issues/466) | no milestone | $5.94 | $4.46 | — | $1.48 | — | — / 1 | 64 |
| [Kinetra-Lab#902](https://github.com/SMB-M87/Kinetra-Lab/issues/902) | no milestone | $5.92 | $5.92 | — | — | — | — / — | 118 |
| [Kinetra#647](https://github.com/SMB-M87/Kinetra/issues/647) | no milestone | $5.92 | $5.92 | — | — | — | — / — | 88 |
| [Kinetra#846](https://github.com/SMB-M87/Kinetra/issues/846) | no milestone | $5.90 | $5.90 | — | — | — | — / — | 113 |
| [Kinetra#489](https://github.com/SMB-M87/Kinetra/issues/489) | no milestone | $5.88 | $5.88 | — | — | — | — / — | 44 |
| [Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/issues/718) | v0.3.0 | $5.80 | $5.80 | — | — | — | — / — | 64 |
| [Kinetra-Lab#815](https://github.com/SMB-M87/Kinetra-Lab/issues/815) | no milestone | $5.78 | $5.78 | — | — | — | — / — | 74 |
| [Kinetra-Lab#1116](https://github.com/SMB-M87/Kinetra-Lab/issues/1116) | no milestone | $5.77 | $3.37 | — | $2.40 | — | — / 1 | 67 |
| [Kinetra-Lab#1504](https://github.com/SMB-M87/Kinetra-Lab/issues/1504) | no milestone | $5.77 | $5.77 | — | — | — | — / — | 73 |
| [Kinetra#494](https://github.com/SMB-M87/Kinetra/issues/494) | v0.3.0 | $5.70 | $5.70 | — | — | — | — / — | 78 |
| [Kinetra#785](https://github.com/SMB-M87/Kinetra/issues/785) | v0.3.0 | $5.70 | $5.70 | — | — | — | — / — | 97 |
| [Kinetra-Lab#475](https://github.com/SMB-M87/Kinetra-Lab/issues/475) | v0.3.0 | $5.67 | $5.67 | — | — | — | — / — | 37 |
| [Kinetra-Lab#1158](https://github.com/SMB-M87/Kinetra-Lab/issues/1158) | v0.3.0 | $5.65 | $0.00 | $1.68 | $3.96 | — | 0 / 0 | 97 |
| [Kinetra-Lab#1575](https://github.com/SMB-M87/Kinetra-Lab/issues/1575) | no milestone | $5.63 | $5.63 | — | — | — | — / — | 59 |
| [Kinetra-Lab#1188](https://github.com/SMB-M87/Kinetra-Lab/issues/1188) | v0.3.0 | $5.61 | — | — | $5.61 | — | — / 5 | 95 |
| [Kinetra-Lab#908](https://github.com/SMB-M87/Kinetra-Lab/issues/908) | v0.3.0 | $5.59 | $5.59 | — | — | — | — / — | 54 |
| [Kinetra-Lab#1316](https://github.com/SMB-M87/Kinetra-Lab/issues/1316) | v0.3.0 | $5.58 | $1.32 | — | — | $4.26 | — / — | 52 |
| [Kinetra-Lab#494](https://github.com/SMB-M87/Kinetra-Lab/issues/494) | v0.3.0 | $5.58 | — | — | — | $5.58 | — / — | 69 |
| [Kinetra-Lab#839](https://github.com/SMB-M87/Kinetra-Lab/issues/839) | no milestone | $5.57 | $5.57 | — | — | — | — / — | 55 |
| [Kinetra-Lab#969](https://github.com/SMB-M87/Kinetra-Lab/issues/969) | no milestone | $5.53 | $5.53 | — | — | — | — / — | 54 |
| [Kinetra-Lab#1551](https://github.com/SMB-M87/Kinetra-Lab/issues/1551) | no milestone | $5.52 | $5.52 | — | — | — | — / — | 64 |
| [Kinetra-Lab#951](https://github.com/SMB-M87/Kinetra-Lab/issues/951) | v0.3.0 | $5.49 | $5.49 | — | — | — | — / — | 76 |
| [Kinetra#870](https://github.com/SMB-M87/Kinetra/issues/870) | no milestone | $5.49 | $5.49 | — | — | — | — / — | 70 |
| [Kinetra#729](https://github.com/SMB-M87/Kinetra/issues/729) | no milestone | $5.48 | $5.48 | — | — | — | — / — | 116 |
| [Kinetra#711](https://github.com/SMB-M87/Kinetra/issues/711) | v0.3.0 | $5.48 | $5.48 | — | — | — | — / — | 78 |
| [Kinetra#599](https://github.com/SMB-M87/Kinetra/issues/599) | no milestone | $5.46 | $5.46 | — | — | — | — / — | 85 |
| [Kinetra-Lab#1687](https://github.com/SMB-M87/Kinetra-Lab/issues/1687) | no milestone | $5.46 | $5.46 | — | — | — | — / — | 73 |
| [Kinetra-Lab#817](https://github.com/SMB-M87/Kinetra-Lab/issues/817) | no milestone | $5.45 | $5.45 | — | — | — | — / — | 65 |
| [Kinetra-Lab#1486](https://github.com/SMB-M87/Kinetra-Lab/issues/1486) | v0.3.0 | $5.44 | $5.44 | — | — | — | — / — | 84 |
| [Kinetra-Lab#977](https://github.com/SMB-M87/Kinetra-Lab/issues/977) | no milestone | $5.44 | $5.44 | — | — | — | — / — | 77 |
| [Kinetra#512](https://github.com/SMB-M87/Kinetra/issues/512) | no milestone | $5.41 | $5.41 | — | — | — | — / — | 120 |
| [Kinetra-Lab#791](https://github.com/SMB-M87/Kinetra-Lab/issues/791) | v0.3.0 | $5.33 | $5.33 | — | — | — | — / — | 64 |
| [Kinetra#344](https://github.com/SMB-M87/Kinetra/issues/344) | no milestone | $5.33 | $5.33 | — | — | — | — / — | 84 |
| [Kinetra-Lab#1005](https://github.com/SMB-M87/Kinetra-Lab/issues/1005) | v0.3.0 | $5.32 | — | — | — | $5.32 | — / — | 75 |
| [Kinetra#705](https://github.com/SMB-M87/Kinetra/issues/705) | v0.3.0 | $5.31 | $4.75 | — | $0.56 | — | — / 0 | 68 |
| [Kinetra-Lab#1595](https://github.com/SMB-M87/Kinetra-Lab/issues/1595) | no milestone | $5.31 | $5.31 | — | — | — | — / — | 57 |
| [Kinetra-Lab#971](https://github.com/SMB-M87/Kinetra-Lab/issues/971) | v0.3.0 | $5.31 | $5.31 | — | — | — | — / — | 52 |
| [Kinetra#742](https://github.com/SMB-M87/Kinetra/issues/742) | v0.3.0 | $5.29 | $5.29 | — | — | — | — / — | 61 |
| [Kinetra#513](https://github.com/SMB-M87/Kinetra/issues/513) | no milestone | $5.27 | $5.27 | — | — | — | — / — | 126 |
| [Kinetra-Lab#1364](https://github.com/SMB-M87/Kinetra-Lab/issues/1364) | v0.3.0 | $5.23 | $4.60 | — | $0.63 | — | — / 0 | 49 |
| [Kinetra#514](https://github.com/SMB-M87/Kinetra/issues/514) | no milestone | $5.21 | $5.21 | — | — | — | — / — | 75 |
| [Kinetra#500](https://github.com/SMB-M87/Kinetra/issues/500) | v0.3.0 | $5.20 | $3.26 | — | $1.94 | — | — / 2 | 67 |
| [Kinetra-Lab#1328](https://github.com/SMB-M87/Kinetra-Lab/issues/1328) | v0.3.0 | $5.15 | $5.15 | — | — | — | — / — | 46 |
| [Kinetra-Lab#1433](https://github.com/SMB-M87/Kinetra-Lab/issues/1433) | v0.3.0 | $5.10 | $5.10 | — | — | — | — / — | 54 |
| [Kinetra-Lab#1060](https://github.com/SMB-M87/Kinetra-Lab/issues/1060) | v0.3.0 | $5.06 | $5.06 | — | — | — | — / — | 61 |
| [Kinetra-Lab#821](https://github.com/SMB-M87/Kinetra-Lab/issues/821) | v0.3.0 | $5.04 | $5.04 | — | — | — | — / — | 39 |
| [Kinetra#854](https://github.com/SMB-M87/Kinetra/issues/854) | no milestone | $5.03 | $5.03 | — | — | — | — / — | 88 |
| [Kinetra#937](https://github.com/SMB-M87/Kinetra/issues/937) | no milestone | $4.99 | $4.99 | — | — | — | — / — | 81 |
| [Kinetra-Lab#1336](https://github.com/SMB-M87/Kinetra-Lab/issues/1336) | no milestone | $4.97 | $4.97 | — | — | — | — / — | 60 |
| [Kinetra-Lab#1038](https://github.com/SMB-M87/Kinetra-Lab/issues/1038) | v0.3.0 | $4.96 | $3.75 | — | $1.21 | — | — / 1 | 43 |
| [Kinetra#409](https://github.com/SMB-M87/Kinetra/issues/409) | no milestone | $4.93 | $4.93 | — | — | — | — / — | 62 |
| [Kinetra-Lab#1269](https://github.com/SMB-M87/Kinetra-Lab/issues/1269) | v0.3.0 | $4.92 | $4.92 | — | — | — | — / — | 71 |
| [Kinetra-Lab#796](https://github.com/SMB-M87/Kinetra-Lab/issues/796) | no milestone | $4.91 | $4.91 | — | — | — | — / — | 54 |
| [Kinetra-Lab#1073](https://github.com/SMB-M87/Kinetra-Lab/issues/1073) | v0.3.0 | $4.82 | $4.82 | — | — | — | — / — | 11 |
| [Kinetra#456](https://github.com/SMB-M87/Kinetra/issues/456) | no milestone | $4.81 | $2.42 | $1.29 | $1.10 | — | 1 / 0 | 65 |
| [Kinetra-Lab#1623](https://github.com/SMB-M87/Kinetra-Lab/issues/1623) | no milestone | $4.81 | $4.81 | — | — | — | — / — | 57 |
| [Kinetra#442](https://github.com/SMB-M87/Kinetra/issues/442) | no milestone | $4.80 | $4.80 | — | — | — | — / — | 69 |
| [Kinetra-Lab#1561](https://github.com/SMB-M87/Kinetra-Lab/issues/1561) | v0.3.0 | $4.79 | $4.79 | — | — | — | — / — | 44 |
| [Kinetra-Lab#882](https://github.com/SMB-M87/Kinetra-Lab/issues/882) | v0.3.0 | $4.79 | $4.79 | — | — | — | — / — | 98 |
| [Kinetra-Lab#1492](https://github.com/SMB-M87/Kinetra-Lab/issues/1492) | no milestone | $4.79 | $4.79 | — | — | — | — / — | 67 |
| [Kinetra#463](https://github.com/SMB-M87/Kinetra/issues/463) | no milestone | $4.76 | $4.22 | — | $0.53 | — | — / 0 | 50 |
| [Kinetra-Lab#501](https://github.com/SMB-M87/Kinetra-Lab/issues/501) | v0.3.0 | $4.74 | $4.74 | — | — | — | — / — | 58 |
| [Kinetra-Lab#1672](https://github.com/SMB-M87/Kinetra-Lab/issues/1672) | no milestone | $4.72 | $4.72 | — | — | — | — / — | 55 |
| [Kinetra-Lab#860](https://github.com/SMB-M87/Kinetra-Lab/issues/860) | no milestone | $4.72 | $4.72 | — | — | — | — / — | 72 |
| [Kinetra-Lab#849](https://github.com/SMB-M87/Kinetra-Lab/issues/849) | v0.3.0 | $4.70 | $4.70 | — | — | — | — / — | 67 |
| [Kinetra-Lab#855](https://github.com/SMB-M87/Kinetra-Lab/issues/855) | no milestone | $4.69 | $4.69 | — | — | — | — / — | 71 |
| [Kinetra#882](https://github.com/SMB-M87/Kinetra/issues/882) | no milestone | $4.68 | $4.68 | — | — | — | — / — | 16 |
| [Kinetra#576](https://github.com/SMB-M87/Kinetra/issues/576) | no milestone | $4.67 | $3.52 | — | $1.14 | — | — / 2 | 83 |
| [Kinetra#731](https://github.com/SMB-M87/Kinetra/issues/731) | v0.3.0 | $4.64 | $3.11 | — | — | $1.53 | — / — | 64 |
| [Kinetra#383](https://github.com/SMB-M87/Kinetra/issues/383) | no milestone | $4.64 | $4.64 | — | — | — | — / — | 73 |
| [Kinetra-Lab#1075](https://github.com/SMB-M87/Kinetra-Lab/issues/1075) | v0.3.0 | $4.63 | — | — | — | $4.63 | — / — | 75 |
| [Kinetra-Lab#1011](https://github.com/SMB-M87/Kinetra-Lab/issues/1011) | v0.3.0 | $4.62 | $3.43 | $1.20 | — | — | 0 / — | 48 |
| [Kinetra-Lab#1646](https://github.com/SMB-M87/Kinetra-Lab/issues/1646) | no milestone | $4.60 | $4.60 | — | — | — | — / — | 61 |
| [Kinetra#784](https://github.com/SMB-M87/Kinetra/issues/784) | v0.3.0 | $4.57 | $3.96 | — | $0.61 | — | — / 0 | 55 |
| [Kinetra#698](https://github.com/SMB-M87/Kinetra/issues/698) | v0.3.0 | $4.55 | $3.68 | — | $0.88 | — | — / 0 | 59 |
| [Kinetra-Lab#852](https://github.com/SMB-M87/Kinetra-Lab/issues/852) | no milestone | $4.55 | $4.55 | — | — | — | — / — | 67 |
| [Kinetra#855](https://github.com/SMB-M87/Kinetra/issues/855) | no milestone | $4.52 | $3.19 | — | $1.32 | — | — / 0 | 54 |
| [Kinetra-Lab#1298](https://github.com/SMB-M87/Kinetra-Lab/issues/1298) | v0.3.0 | $4.51 | — | — | — | $4.51 | — / — | 44 |
| [Kinetra-Lab#854](https://github.com/SMB-M87/Kinetra-Lab/issues/854) | v0.3.0 | $4.49 | $4.49 | — | — | — | — / — | 52 |
| [Kinetra#761](https://github.com/SMB-M87/Kinetra/issues/761) | v0.3.0 | $4.49 | $4.49 | — | — | — | — / — | 35 |
| [Kinetra-Lab#1271](https://github.com/SMB-M87/Kinetra-Lab/issues/1271) | no milestone | $4.48 | — | — | — | $4.48 | — / — | 54 |
| [Kinetra#440](https://github.com/SMB-M87/Kinetra/issues/440) | v0.3.0 | $4.48 | $4.48 | — | — | $0.00 | — / — | 46 |
| [Kinetra#419](https://github.com/SMB-M87/Kinetra/issues/419) | no milestone | $4.46 | $4.46 | — | — | — | — / — | 60 |
| [Kinetra-Lab#781](https://github.com/SMB-M87/Kinetra-Lab/issues/781) | v0.3.0 | $4.41 | $4.41 | — | — | — | — / — | 50 |
| [Kinetra#353](https://github.com/SMB-M87/Kinetra/issues/353) | v0.3.0 | $4.41 | $4.41 | — | — | — | — / — | 68 |
| [Kinetra#128](https://github.com/SMB-M87/Kinetra/issues/128) | v0.3.0 | $4.39 | $4.39 | — | — | $0.00 | — / — | 32 |
| [Kinetra-Lab#1704](https://github.com/SMB-M87/Kinetra-Lab/issues/1704) | no milestone | $4.36 | $4.36 | — | — | — | — / — | 40 |
| [Kinetra-Lab#992](https://github.com/SMB-M87/Kinetra-Lab/issues/992) | no milestone | $4.36 | $4.36 | — | — | — | — / — | 54 |
| [Kinetra#322](https://github.com/SMB-M87/Kinetra/issues/322) | no milestone | $4.34 | $4.34 | — | — | — | — / — | 52 |
| [Kinetra-Lab#879](https://github.com/SMB-M87/Kinetra-Lab/issues/879) | no milestone | $4.33 | $4.33 | — | — | — | — / — | 67 |
| [Kinetra#708](https://github.com/SMB-M87/Kinetra/issues/708) | no milestone | $4.32 | $4.32 | — | — | — | — / — | 63 |
| [Kinetra-Lab#1008](https://github.com/SMB-M87/Kinetra-Lab/issues/1008) | no milestone | $4.29 | $4.29 | — | — | — | — / — | 57 |
| [Kinetra-Lab#1069](https://github.com/SMB-M87/Kinetra-Lab/issues/1069) | v0.3.0 | $4.29 | $4.29 | — | — | — | — / — | 69 |
| [Kinetra-Lab#1066](https://github.com/SMB-M87/Kinetra-Lab/issues/1066) | v0.3.0 | $4.29 | $4.29 | — | — | — | — / — | 32 |
| [Kinetra-Lab#850](https://github.com/SMB-M87/Kinetra-Lab/issues/850) | no milestone | $4.26 | $4.26 | — | — | — | — / — | 65 |
| [Kinetra-Lab#1299](https://github.com/SMB-M87/Kinetra-Lab/issues/1299) | v0.3.0 | $4.26 | $4.26 | — | — | — | — / — | 25 |
| [Kinetra-Lab#1717](https://github.com/SMB-M87/Kinetra-Lab/issues/1717) | no milestone | $4.25 | $4.25 | — | — | — | — / — | 21 |
| [Kinetra#555](https://github.com/SMB-M87/Kinetra/issues/555) | no milestone | $4.20 | $3.30 | — | $0.90 | — | — / 1 | 53 |
| [Kinetra-Lab#1004](https://github.com/SMB-M87/Kinetra-Lab/issues/1004) | v0.3.0 | $4.18 | $4.18 | — | — | — | — / — | 54 |
| [Kinetra-Lab#1739](https://github.com/SMB-M87/Kinetra-Lab/issues/1739) | no milestone | $4.17 | $4.17 | — | — | — | — / — | 50 |
| [Kinetra-Lab#1352](https://github.com/SMB-M87/Kinetra-Lab/issues/1352) | v0.3.0 | $4.13 | — | — | — | $4.13 | — / — | 64 |
| [Kinetra#468](https://github.com/SMB-M87/Kinetra/issues/468) | no milestone | $4.12 | $4.12 | — | — | — | — / — | 35 |
| [Kinetra#413](https://github.com/SMB-M87/Kinetra/issues/413) | no milestone | $4.09 | $4.09 | — | — | — | — / — | 49 |
| [Kinetra-Lab#1126](https://github.com/SMB-M87/Kinetra-Lab/issues/1126) | v0.3.0 | $4.07 | $4.07 | — | — | — | — / — | 47 |
| [Kinetra#541](https://github.com/SMB-M87/Kinetra/issues/541) | no milestone | $4.05 | $4.05 | — | — | — | — / — | 50 |
| [Kinetra-Lab#1585](https://github.com/SMB-M87/Kinetra-Lab/issues/1585) | no milestone | $4.05 | $3.49 | — | $0.56 | — | — / 0 | 45 |
| [Kinetra-Lab#747](https://github.com/SMB-M87/Kinetra-Lab/issues/747) | no milestone | $4.04 | $4.04 | — | — | — | — / — | 55 |
| [Kinetra#312](https://github.com/SMB-M87/Kinetra/issues/312) | no milestone | $4.00 | $4.00 | — | — | — | — / — | 67 |
| [Kinetra#317](https://github.com/SMB-M87/Kinetra/issues/317) | no milestone | $4.00 | $4.00 | — | — | — | — / — | 51 |
| [Kinetra#567](https://github.com/SMB-M87/Kinetra/issues/567) | no milestone | $3.99 | $3.05 | — | $0.94 | — | — / 0 | 130 |
| [Kinetra#669](https://github.com/SMB-M87/Kinetra/issues/669) | v0.3.0 | $3.97 | — | — | — | $3.97 | — / — | 44 |
| [Kinetra-Lab#1709](https://github.com/SMB-M87/Kinetra-Lab/issues/1709) | no milestone | $3.96 | $0.76 | — | $3.20 | — | — / 0 | 54 |
| [Kinetra#465](https://github.com/SMB-M87/Kinetra/issues/465) | v0.3.0 | $3.94 | $3.94 | — | — | — | — / — | 71 |
| [Kinetra-Lab#1107](https://github.com/SMB-M87/Kinetra-Lab/issues/1107) | no milestone | $3.92 | $3.92 | — | — | — | — / — | 66 |
| [Kinetra-Lab#1000](https://github.com/SMB-M87/Kinetra-Lab/issues/1000) | v0.3.0 | $3.91 | — | — | — | $3.91 | — / — | 36 |
| [Kinetra-Lab#1643](https://github.com/SMB-M87/Kinetra-Lab/issues/1643) | no milestone | $3.91 | $3.35 | — | $0.56 | — | — / 0 | 41 |
| [Kinetra-Lab#923](https://github.com/SMB-M87/Kinetra-Lab/issues/923) | no milestone | $3.90 | $3.90 | — | — | — | — / — | 61 |
| [Kinetra#264](https://github.com/SMB-M87/Kinetra/issues/264) | no milestone | $3.89 | $2.61 | — | — | $1.28 | — / — | 43 |
| [Kinetra#402](https://github.com/SMB-M87/Kinetra/issues/402) | v0.3.0 | $3.88 | $3.88 | — | — | — | — / — | 34 |
| [Kinetra-Lab#1736](https://github.com/SMB-M87/Kinetra-Lab/issues/1736) | no milestone | $3.87 | $3.87 | — | — | — | — / — | 56 |
| [Kinetra#459](https://github.com/SMB-M87/Kinetra/issues/459) | no milestone | $3.87 | $3.87 | — | — | — | — / — | 54 |
| [Kinetra-Lab#857](https://github.com/SMB-M87/Kinetra-Lab/issues/857) | no milestone | $3.85 | $3.85 | — | — | — | — / — | 60 |
| [Kinetra-Lab#1445](https://github.com/SMB-M87/Kinetra-Lab/issues/1445) | no milestone | $3.83 | $3.83 | — | — | — | — / — | 52 |
| [Kinetra-Lab#758](https://github.com/SMB-M87/Kinetra-Lab/issues/758) | v0.3.0 | $3.83 | $3.83 | — | — | — | — / — | 43 |
| [Kinetra-Lab#1208](https://github.com/SMB-M87/Kinetra-Lab/issues/1208) | v0.3.0 | $3.82 | $3.82 | — | — | — | — / — | 55 |
| [Kinetra-Lab#1039](https://github.com/SMB-M87/Kinetra-Lab/issues/1039) | no milestone | $3.80 | $3.80 | — | — | — | — / — | 52 |
| [Kinetra-Lab#870](https://github.com/SMB-M87/Kinetra-Lab/issues/870) | v0.3.0 | $3.77 | $3.77 | — | — | — | — / — | 57 |
| [Kinetra#400](https://github.com/SMB-M87/Kinetra/issues/400) | no milestone | $3.76 | $3.76 | — | — | — | — / — | 25 |
| [Kinetra#509](https://github.com/SMB-M87/Kinetra/issues/509) | no milestone | $3.76 | $3.76 | — | — | — | — / — | 59 |
| [Kinetra-Lab#1650](https://github.com/SMB-M87/Kinetra-Lab/issues/1650) | no milestone | $3.74 | $3.74 | — | — | — | — / — | 47 |
| [Kinetra#869](https://github.com/SMB-M87/Kinetra/issues/869) | no milestone | $3.70 | $3.70 | — | — | — | — / — | 26 |
| [Kinetra-Lab#1678](https://github.com/SMB-M87/Kinetra-Lab/issues/1678) | no milestone | $3.70 | $3.70 | — | — | — | — / — | 51 |
| [Kinetra-Lab#1696](https://github.com/SMB-M87/Kinetra-Lab/issues/1696) | no milestone | $3.70 | $3.70 | — | — | — | — / — | 33 |
| [Kinetra-Lab#1124](https://github.com/SMB-M87/Kinetra-Lab/issues/1124) | no milestone | $3.68 | $3.68 | — | — | — | — / — | 34 |
| [Kinetra-Lab#1170](https://github.com/SMB-M87/Kinetra-Lab/issues/1170) | v0.3.0 | $3.68 | $3.68 | — | — | — | — / — | 51 |
| [Kinetra-Lab#1231](https://github.com/SMB-M87/Kinetra-Lab/issues/1231) | v0.3.0 | $3.67 | $3.31 | — | $0.36 | — | — / 0 | 82 |
| [Kinetra#321](https://github.com/SMB-M87/Kinetra/issues/321) | no milestone | $3.61 | $3.61 | — | — | — | — / — | 43 |
| [Kinetra-Lab#1409](https://github.com/SMB-M87/Kinetra-Lab/issues/1409) | no milestone | $3.61 | $3.61 | — | — | — | — / — | 51 |
| [Kinetra#927](https://github.com/SMB-M87/Kinetra/issues/927) | no milestone | $3.60 | $3.60 | — | — | — | — / — | 41 |
| [Kinetra#897](https://github.com/SMB-M87/Kinetra/issues/897) | no milestone | $3.59 | $3.59 | — | — | — | — / — | 23 |
| [Kinetra-Lab#743](https://github.com/SMB-M87/Kinetra-Lab/issues/743) | v0.3.0 | $3.55 | $3.55 | — | — | — | — / — | 34 |
| [Kinetra#530](https://github.com/SMB-M87/Kinetra/issues/530) | no milestone | $3.52 | $3.52 | — | — | — | — / — | 60 |
| [Kinetra#852](https://github.com/SMB-M87/Kinetra/issues/852) | no milestone | $3.50 | $3.50 | — | — | — | — / — | 21 |
| [Kinetra#270](https://github.com/SMB-M87/Kinetra/issues/270) | v0.3.0 | $3.48 | $3.48 | — | — | — | — / — | 57 |
| [Kinetra#310](https://github.com/SMB-M87/Kinetra/issues/310) | no milestone | $3.47 | $3.47 | — | — | — | — / — | 61 |
| [Kinetra-Lab#1729](https://github.com/SMB-M87/Kinetra-Lab/issues/1729) | no milestone | $3.46 | $3.46 | — | — | — | — / — | 42 |
| [Kinetra#453](https://github.com/SMB-M87/Kinetra/issues/453) | v0.3.0 | $3.45 | $1.41 | $1.04 | $1.01 | — | 0 / 0 | 43 |
| [Kinetra-Lab#1417](https://github.com/SMB-M87/Kinetra-Lab/issues/1417) | v0.3.0 | $3.45 | $3.45 | — | — | — | — / — | 53 |
| [Kinetra#642](https://github.com/SMB-M87/Kinetra/issues/642) | v0.3.0 | $3.42 | $3.42 | — | — | — | — / — | 32 |
| [Kinetra-Lab#1315](https://github.com/SMB-M87/Kinetra-Lab/issues/1315) | v0.3.0 | $3.41 | $2.80 | — | $0.62 | — | — / 0 | 51 |
| [Kinetra#293](https://github.com/SMB-M87/Kinetra/issues/293) | no milestone | $3.39 | $3.39 | — | — | — | — / — | 60 |
| [Kinetra#315](https://github.com/SMB-M87/Kinetra/issues/315) | no milestone | $3.39 | $3.39 | — | — | — | — / — | 69 |
| [Kinetra-Lab#1181](https://github.com/SMB-M87/Kinetra-Lab/issues/1181) | v0.3.0 | $3.37 | $3.37 | — | — | — | — / — | 18 |
| [Kinetra-Lab#1601](https://github.com/SMB-M87/Kinetra-Lab/issues/1601) | no milestone | $3.36 | $3.36 | — | — | — | — / — | 33 |
| [Kinetra-Lab#1653](https://github.com/SMB-M87/Kinetra-Lab/issues/1653) | no milestone | $3.36 | $3.36 | — | — | — | — / — | 47 |
| [Kinetra#878](https://github.com/SMB-M87/Kinetra/issues/878) | no milestone | $3.35 | $3.35 | — | — | — | — / — | 65 |
| [Kinetra#415](https://github.com/SMB-M87/Kinetra/issues/415) | v0.3.0 | $3.35 | $3.35 | — | — | — | — / — | 57 |
| [Kinetra#477](https://github.com/SMB-M87/Kinetra/issues/477) | v0.3.0 | $3.33 | $3.33 | — | — | — | — / — | 39 |
| [Kinetra#313](https://github.com/SMB-M87/Kinetra/issues/313) | no milestone | $3.32 | $3.32 | — | — | — | — / — | 52 |
| [Kinetra-Lab#1685](https://github.com/SMB-M87/Kinetra-Lab/issues/1685) | no milestone | $3.27 | $3.27 | — | — | — | — / — | 60 |
| [Kinetra#673](https://github.com/SMB-M87/Kinetra/issues/673) | v0.3.0 | $3.24 | $3.24 | — | — | — | — / — | 59 |
| [Kinetra-Lab#1385](https://github.com/SMB-M87/Kinetra-Lab/issues/1385) | v0.3.0 | $3.24 | $3.24 | — | — | — | — / — | 29 |
| [Kinetra#462](https://github.com/SMB-M87/Kinetra/issues/462) | v0.3.0 | $3.23 | $2.05 | — | $1.18 | — | — / 0 | 27 |
| [Kinetra#709](https://github.com/SMB-M87/Kinetra/issues/709) | v0.3.0 | $3.20 | $1.68 | — | $1.52 | — | — / 0 | 45 |
| [Kinetra#457](https://github.com/SMB-M87/Kinetra/issues/457) | no milestone | $3.19 | $3.19 | — | — | — | — / — | 46 |
| [Kinetra-Lab#1019](https://github.com/SMB-M87/Kinetra-Lab/issues/1019) | v0.3.0 | $3.18 | $3.18 | — | — | — | — / — | 23 |
| [Kinetra#460](https://github.com/SMB-M87/Kinetra/issues/460) | v0.3.0 | $3.17 | $3.17 | — | — | — | — / — | 52 |
| [Kinetra-Lab#1193](https://github.com/SMB-M87/Kinetra-Lab/issues/1193) | v0.3.0 | $3.14 | — | — | — | $3.14 | — / — | 59 |
| [Kinetra#583](https://github.com/SMB-M87/Kinetra/issues/583) | v0.3.0 | $3.13 | $2.35 | — | $0.78 | — | — / 0 | 36 |
| [Kinetra#399](https://github.com/SMB-M87/Kinetra/issues/399) | no milestone | $3.13 | $3.13 | — | — | — | — / — | 44 |
| [Kinetra-Lab#1030](https://github.com/SMB-M87/Kinetra-Lab/issues/1030) | v0.3.0 | $3.12 | $3.12 | — | — | — | — / — | 32 |
| [Kinetra-Lab#1421](https://github.com/SMB-M87/Kinetra-Lab/issues/1421) | v0.3.0 | $3.11 | — | — | $3.11 | — | — / 1 | 55 |
| [Kinetra#892](https://github.com/SMB-M87/Kinetra/issues/892) | no milestone | $3.06 | $3.06 | — | — | — | — / — | 37 |
| [Kinetra#687](https://github.com/SMB-M87/Kinetra/issues/687) | v0.3.0 | $3.05 | $2.45 | — | $0.60 | — | — / 0 | 44 |
| [Kinetra#800](https://github.com/SMB-M87/Kinetra/issues/800) | v0.3.0 | $3.05 | — | — | $3.05 | — | — / 1 | 44 |
| [Kinetra-Lab#1347](https://github.com/SMB-M87/Kinetra-Lab/issues/1347) | no milestone | $3.01 | $3.01 | — | — | — | — / — | 44 |
| [Kinetra-Lab#1576](https://github.com/SMB-M87/Kinetra-Lab/issues/1576) | no milestone | $3.01 | $3.01 | — | — | — | — / — | 4 |
| [Kinetra-Lab#1294](https://github.com/SMB-M87/Kinetra-Lab/issues/1294) | v0.3.0 | $3.00 | $3.00 | — | — | — | — / — | 42 |
| [Kinetra#812](https://github.com/SMB-M87/Kinetra/issues/812) | no milestone | $2.96 | $2.96 | — | — | — | — / — | 29 |
| [Kinetra-Lab#774](https://github.com/SMB-M87/Kinetra-Lab/issues/774) | v0.3.0 | $2.92 | $2.92 | — | — | — | — / — | 35 |
| [Kinetra-Lab#1459](https://github.com/SMB-M87/Kinetra-Lab/issues/1459) | no milestone | $2.92 | $2.92 | — | — | — | — / — | 34 |
| [Kinetra#902](https://github.com/SMB-M87/Kinetra/issues/902) | no milestone | $2.91 | $2.41 | — | $0.50 | — | — / 0 | 31 |
| [Kinetra-Lab#810](https://github.com/SMB-M87/Kinetra-Lab/issues/810) | no milestone | $2.90 | $2.90 | — | — | — | — / — | 24 |
| [Kinetra#710](https://github.com/SMB-M87/Kinetra/issues/710) | v0.3.0 | $2.88 | $1.39 | — | $1.49 | — | — / 0 | 38 |
| [Kinetra#672](https://github.com/SMB-M87/Kinetra/issues/672) | v0.3.0 | $2.87 | $0.56 | — | — | $2.31 | — / — | 39 |
| [Kinetra-Lab#953](https://github.com/SMB-M87/Kinetra-Lab/issues/953) | v0.3.0 | $2.85 | $2.85 | — | — | — | — / — | 34 |
| [Kinetra#359](https://github.com/SMB-M87/Kinetra/issues/359) | v0.3.0 | $2.84 | $2.84 | — | — | — | — / — | 55 |
| [Kinetra-Lab#1127](https://github.com/SMB-M87/Kinetra-Lab/issues/1127) | v0.3.0 | $2.83 | — | — | — | $2.83 | — / — | 35 |
| [Kinetra-Lab#1569](https://github.com/SMB-M87/Kinetra-Lab/issues/1569) | no milestone | $2.83 | $2.83 | — | — | — | — / — | 16 |
| [Kinetra#637](https://github.com/SMB-M87/Kinetra/issues/637) | v0.3.0 | $2.81 | $2.81 | — | — | — | — / — | 34 |
| [Kinetra-Lab#1514](https://github.com/SMB-M87/Kinetra-Lab/issues/1514) | no milestone | $2.80 | $2.80 | — | — | — | — / — | 33 |
| [Kinetra#488](https://github.com/SMB-M87/Kinetra/issues/488) | v0.3.0 | $2.80 | $2.80 | — | — | — | — / — | 28 |
| [Kinetra-Lab#1397](https://github.com/SMB-M87/Kinetra-Lab/issues/1397) | v0.3.0 | $2.79 | $2.25 | — | $0.54 | — | — / 0 | 35 |
| [Kinetra#397](https://github.com/SMB-M87/Kinetra/issues/397) | no milestone | $2.78 | $2.78 | — | — | — | — / — | 45 |
| [Kinetra-Lab#1340](https://github.com/SMB-M87/Kinetra-Lab/issues/1340) | v0.3.0 | $2.77 | $2.77 | — | — | — | — / — | 35 |
| [Kinetra-Lab#1353](https://github.com/SMB-M87/Kinetra-Lab/issues/1353) | v0.3.0 | $2.76 | $2.76 | — | — | — | — / — | 39 |
| [Kinetra#942](https://github.com/SMB-M87/Kinetra/issues/942) | no milestone | $2.76 | $2.76 | — | — | — | — / — | 28 |
| [Kinetra#539](https://github.com/SMB-M87/Kinetra/issues/539) | v0.3.0 | $2.75 | $2.75 | — | — | — | — / — | 32 |
| [Kinetra-Lab#926](https://github.com/SMB-M87/Kinetra-Lab/issues/926) | v0.3.0 | $2.73 | $2.73 | — | — | — | — / — | 44 |
| [Kinetra-Lab#924](https://github.com/SMB-M87/Kinetra-Lab/issues/924) | v0.3.0 | $2.70 | $2.70 | — | — | — | — / — | 51 |
| [Kinetra-Lab#952](https://github.com/SMB-M87/Kinetra-Lab/issues/952) | v0.3.0 | $2.68 | $2.68 | — | — | — | — / — | 32 |
| [Kinetra-Lab#1726](https://github.com/SMB-M87/Kinetra-Lab/issues/1726) | no milestone | $2.68 | $2.68 | — | — | — | — / — | 24 |
| [Kinetra#275](https://github.com/SMB-M87/Kinetra/issues/275) | v0.3.0 | $2.66 | $2.66 | — | — | — | — / — | 47 |
| [Kinetra#374](https://github.com/SMB-M87/Kinetra/issues/374) | no milestone | $2.65 | $2.65 | — | — | — | — / — | 31 |
| [Kinetra#314](https://github.com/SMB-M87/Kinetra/issues/314) | no milestone | $2.60 | $2.60 | — | — | — | — / — | 37 |
| [Kinetra-Lab#1396](https://github.com/SMB-M87/Kinetra-Lab/issues/1396) | no milestone | $2.60 | $2.60 | — | — | — | — / — | 23 |
| [Kinetra#323](https://github.com/SMB-M87/Kinetra/issues/323) | no milestone | $2.58 | $2.58 | — | — | — | — / — | 38 |
| [Kinetra-Lab#872](https://github.com/SMB-M87/Kinetra-Lab/issues/872) | v0.3.0 | $2.55 | $2.55 | — | — | — | — / — | 40 |
| [Kinetra#265](https://github.com/SMB-M87/Kinetra/issues/265) | no milestone | $2.55 | $2.55 | — | — | $0.00 | — / — | 59 |
| [Kinetra#730](https://github.com/SMB-M87/Kinetra/issues/730) | v0.3.0 | $2.55 | — | — | — | $2.55 | — / — | 33 |
| [Kinetra-Lab#988](https://github.com/SMB-M87/Kinetra-Lab/issues/988) | no milestone | $2.51 | $2.51 | — | — | — | — / — | 33 |
| [Kinetra-Lab#1258](https://github.com/SMB-M87/Kinetra-Lab/issues/1258) | no milestone | $2.49 | $1.23 | — | $1.27 | — | — / 0 | 27 |
| [Kinetra#572](https://github.com/SMB-M87/Kinetra/issues/572) | no milestone | $2.46 | $1.20 | — | — | $1.25 | — / — | 27 |
| [Kinetra#451](https://github.com/SMB-M87/Kinetra/issues/451) | no milestone | $2.43 | $2.43 | — | — | — | — / — | 38 |
| [Kinetra#393](https://github.com/SMB-M87/Kinetra/issues/393) | v0.3.0 | $2.43 | $2.43 | — | — | — | — / — | 32 |
| [Kinetra#390](https://github.com/SMB-M87/Kinetra/issues/390) | v0.3.0 | $2.42 | $2.42 | — | — | — | — / — | 30 |
| [Kinetra-Lab#789](https://github.com/SMB-M87/Kinetra-Lab/issues/789) | v0.3.0 | $2.42 | $2.42 | — | — | — | — / — | 22 |
| [Kinetra#654](https://github.com/SMB-M87/Kinetra/issues/654) | v0.3.0 | $2.42 | $0.73 | — | $1.69 | — | — / 3 | 113 |
| [Kinetra#411](https://github.com/SMB-M87/Kinetra/issues/411) | v0.3.0 | $2.42 | $2.42 | — | — | — | — / — | 27 |
| [Kinetra-Lab#974](https://github.com/SMB-M87/Kinetra-Lab/issues/974) | v0.3.0 | $2.40 | $2.40 | — | — | — | — / — | 24 |
| [Kinetra#309](https://github.com/SMB-M87/Kinetra/issues/309) | no milestone | $2.40 | $2.40 | — | — | — | — / — | 41 |
| [Kinetra#725](https://github.com/SMB-M87/Kinetra/issues/725) | v0.3.0 | $2.39 | $1.95 | — | $0.44 | — | — / 0 | 16 |
| [Kinetra-Lab#836](https://github.com/SMB-M87/Kinetra-Lab/issues/836) | v0.3.0 | $2.36 | $2.36 | — | — | — | — / — | 12 |
| [Kinetra-Lab#1491](https://github.com/SMB-M87/Kinetra-Lab/issues/1491) | no milestone | $2.34 | $2.34 | — | — | — | — / — | 46 |
| [Kinetra#331](https://github.com/SMB-M87/Kinetra/issues/331) | no milestone | $2.33 | $2.33 | — | — | — | — / — | 34 |
| [Kinetra#796](https://github.com/SMB-M87/Kinetra/issues/796) | v0.3.0 | $2.30 | — | — | $2.30 | — | — / 0 | 24 |
| [Kinetra#879](https://github.com/SMB-M87/Kinetra/issues/879) | no milestone | $2.29 | $2.29 | — | — | — | — / — | 27 |
| [Kinetra-Lab#1586](https://github.com/SMB-M87/Kinetra-Lab/issues/1586) | no milestone | $2.25 | $2.25 | — | — | — | — / — | 44 |
| [Kinetra#392](https://github.com/SMB-M87/Kinetra/issues/392) | v0.3.0 | $2.22 | $2.22 | — | — | — | — / — | 31 |
| [Kinetra-Lab#831](https://github.com/SMB-M87/Kinetra-Lab/issues/831) | v0.3.0 | $2.22 | $2.22 | — | — | — | — / — | 25 |
| [Kinetra#304](https://github.com/SMB-M87/Kinetra/issues/304) | v0.3.0 | $2.19 | $2.19 | — | — | — | — / — | 26 |
| [Kinetra#556](https://github.com/SMB-M87/Kinetra/issues/556) | v0.3.0 | $2.19 | $2.19 | — | — | — | — / — | 48 |
| [Kinetra#641](https://github.com/SMB-M87/Kinetra/issues/641) | v0.3.0 | $2.19 | — | — | — | $2.19 | — / — | 39 |
| [Kinetra-Lab#1272](https://github.com/SMB-M87/Kinetra-Lab/issues/1272) | no milestone | $2.16 | $1.56 | — | $0.60 | — | — / 0 | 19 |
| [Kinetra#750](https://github.com/SMB-M87/Kinetra/issues/750) | no milestone | $2.15 | — | — | — | $2.15 | — / — | 25 |
| [Kinetra-Lab#1648](https://github.com/SMB-M87/Kinetra-Lab/issues/1648) | no milestone | $2.14 | $2.14 | — | — | — | — / — | 40 |
| [Kinetra-Lab#917](https://github.com/SMB-M87/Kinetra-Lab/issues/917) | v0.3.0 | $2.14 | $2.14 | — | — | — | — / — | 21 |
| [Kinetra-Lab#928](https://github.com/SMB-M87/Kinetra-Lab/issues/928) | v0.3.0 | $2.14 | $2.14 | — | — | — | — / — | 28 |
| [Kinetra#299](https://github.com/SMB-M87/Kinetra/issues/299) | no milestone | $2.11 | $2.11 | — | — | — | — / — | 22 |
| [Kinetra#621](https://github.com/SMB-M87/Kinetra/issues/621) | v0.3.0 | $2.10 | $2.10 | — | — | — | — / — | 26 |
| [Kinetra-Lab#922](https://github.com/SMB-M87/Kinetra-Lab/issues/922) | v0.3.0 | $2.10 | $2.10 | — | — | — | — / — | 30 |
| [Kinetra-Lab#1322](https://github.com/SMB-M87/Kinetra-Lab/issues/1322) | no milestone | $2.10 | — | — | — | $2.10 | — / — | 17 |
| [Kinetra#945](https://github.com/SMB-M87/Kinetra/issues/945) | no milestone | $2.10 | $2.10 | — | — | — | — / — | 42 |
| [Kinetra-Lab#1184](https://github.com/SMB-M87/Kinetra-Lab/issues/1184) | no milestone | $2.09 | $2.09 | — | — | — | — / — | 22 |
| [Kinetra#475](https://github.com/SMB-M87/Kinetra/issues/475) | v0.3.0 | $2.06 | $2.06 | — | — | — | — / — | 30 |
| [Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/issues/731) | v0.3.0 | $2.05 | $2.05 | — | — | — | — / — | 25 |
| [Kinetra#288](https://github.com/SMB-M87/Kinetra/issues/288) | v0.3.0 | $2.03 | $2.03 | — | — | — | — / — | 45 |
| [Kinetra-Lab#1032](https://github.com/SMB-M87/Kinetra-Lab/issues/1032) | v0.3.0 | $2.01 | — | — | — | $2.01 | — / — | 17 |
| [Kinetra#490](https://github.com/SMB-M87/Kinetra/issues/490) | no milestone | $2.00 | — | — | $2.00 | — | — / 1 | 23 |
| [Kinetra#298](https://github.com/SMB-M87/Kinetra/issues/298) | no milestone | $1.95 | $1.95 | — | — | — | — / — | 32 |
| [Kinetra#348](https://github.com/SMB-M87/Kinetra/issues/348) | no milestone | $1.95 | $1.95 | — | — | — | — / — | 63 |
| [Kinetra#881](https://github.com/SMB-M87/Kinetra/issues/881) | no milestone | $1.94 | $1.94 | — | — | — | — / — | 22 |
| [Kinetra#588](https://github.com/SMB-M87/Kinetra/issues/588) | v0.3.0 | $1.94 | $1.94 | — | — | — | — / — | 19 |
| [Kinetra#558](https://github.com/SMB-M87/Kinetra/issues/558) | no milestone | $1.92 | $1.92 | — | — | — | — / — | 33 |
| [Kinetra#535](https://github.com/SMB-M87/Kinetra/issues/535) | no milestone | $1.92 | $1.92 | — | — | — | — / — | 29 |
| [Kinetra#571](https://github.com/SMB-M87/Kinetra/issues/571) | no milestone | $1.91 | $1.91 | — | — | — | — / — | 19 |
| [Kinetra#305](https://github.com/SMB-M87/Kinetra/issues/305) | v0.3.0 | $1.90 | $1.90 | — | — | — | — / — | 25 |
| [Kinetra-Lab#1025](https://github.com/SMB-M87/Kinetra-Lab/issues/1025) | v0.3.0 | $1.90 | $0.45 | $0.80 | $0.64 | — | 0 / 0 | 21 |
| [Kinetra#311](https://github.com/SMB-M87/Kinetra/issues/311) | no milestone | $1.87 | $1.87 | — | — | — | — / — | 17 |
| [Kinetra#347](https://github.com/SMB-M87/Kinetra/issues/347) | v0.3.0 | $1.87 | $1.87 | — | — | — | — / — | 26 |
| [Kinetra#417](https://github.com/SMB-M87/Kinetra/issues/417) | v0.3.0 | $1.82 | $1.82 | — | — | — | — / — | 19 |
| [Kinetra-Lab#968](https://github.com/SMB-M87/Kinetra-Lab/issues/968) | v0.3.0 | $1.82 | $1.82 | — | — | — | — / — | 32 |
| [Kinetra#734](https://github.com/SMB-M87/Kinetra/issues/734) | no milestone | $1.75 | $1.75 | — | — | — | — / — | 20 |
| [Kinetra#867](https://github.com/SMB-M87/Kinetra/issues/867) | no milestone | $1.75 | $1.75 | — | — | — | — / — | 19 |
| [Kinetra#837](https://github.com/SMB-M87/Kinetra/issues/837) | no milestone | $1.74 | $1.74 | — | — | — | — / — | 21 |
| [Kinetra#563](https://github.com/SMB-M87/Kinetra/issues/563) | v0.3.0 | $1.74 | $1.03 | — | $0.71 | — | — / 0 | 22 |
| [Kinetra#787](https://github.com/SMB-M87/Kinetra/issues/787) | v0.3.0 | $1.72 | $1.72 | — | — | — | — / — | 25 |
| [Kinetra#316](https://github.com/SMB-M87/Kinetra/issues/316) | v0.3.0 | $1.71 | $1.71 | — | — | — | — / — | 21 |
| [Kinetra#581](https://github.com/SMB-M87/Kinetra/issues/581) | no milestone | $1.70 | $1.70 | — | — | — | — / — | 14 |
| [Kinetra#340](https://github.com/SMB-M87/Kinetra/issues/340) | v0.3.0 | $1.68 | $1.68 | — | — | — | — / — | 19 |
| [Kinetra#368](https://github.com/SMB-M87/Kinetra/issues/368) | no milestone | $1.67 | $1.67 | — | — | — | — / — | 10 |
| [Kinetra-Lab#799](https://github.com/SMB-M87/Kinetra-Lab/issues/799) | no milestone | $1.67 | $1.67 | — | — | — | — / — | 17 |
| [Kinetra#926](https://github.com/SMB-M87/Kinetra/issues/926) | no milestone | $1.66 | $1.66 | — | — | — | — / — | 17 |
| [Kinetra#443](https://github.com/SMB-M87/Kinetra/issues/443) | v0.3.0 | $1.65 | — | — | — | $1.65 | — / — | 15 |
| [Kinetra-Lab#793](https://github.com/SMB-M87/Kinetra-Lab/issues/793) | v0.3.0 | $1.65 | $1.65 | — | — | — | — / — | 15 |
| [Kinetra#404](https://github.com/SMB-M87/Kinetra/issues/404) | v0.3.0 | $1.63 | $1.63 | — | — | — | — / — | 25 |
| [Kinetra#334](https://github.com/SMB-M87/Kinetra/issues/334) | v0.3.0 | $1.60 | $1.60 | — | — | $0.00 | — / — | 15 |
| [Kinetra#274](https://github.com/SMB-M87/Kinetra/issues/274) | v0.3.0 | $1.60 | $1.60 | — | — | — | — / — | 20 |
| [Kinetra#362](https://github.com/SMB-M87/Kinetra/issues/362) | v0.3.0 | $1.58 | $1.58 | — | — | — | — / — | 25 |
| [Kinetra#578](https://github.com/SMB-M87/Kinetra/issues/578) | no milestone | $1.58 | $1.58 | — | — | — | — / — | 20 |
| [Kinetra#564](https://github.com/SMB-M87/Kinetra/issues/564) | no milestone | $1.54 | $1.54 | — | — | — | — / — | 33 |
| [Kinetra#318](https://github.com/SMB-M87/Kinetra/issues/318) | v0.3.0 | $1.54 | $1.54 | — | — | — | — / — | 17 |
| [Kinetra#948](https://github.com/SMB-M87/Kinetra/issues/948) | no milestone | $1.54 | $1.54 | — | — | — | — / — | 25 |
| [Kinetra#379](https://github.com/SMB-M87/Kinetra/issues/379) | no milestone | $1.54 | $1.54 | — | — | — | — / — | 24 |
| [Kinetra-Lab#1394](https://github.com/SMB-M87/Kinetra-Lab/issues/1394) | v0.3.0 | $1.53 | $1.53 | — | — | — | — / — | 19 |
| [Kinetra#337](https://github.com/SMB-M87/Kinetra/issues/337) | v0.3.0 | $1.53 | $1.53 | — | — | — | — / — | 43 |
| [Kinetra#332](https://github.com/SMB-M87/Kinetra/issues/332) | v0.3.0 | $1.52 | $1.52 | — | — | — | — / — | 15 |
| [Kinetra#388](https://github.com/SMB-M87/Kinetra/issues/388) | v0.3.0 | $1.52 | $1.52 | — | — | — | — / — | 22 |
| [Kinetra-Lab#763](https://github.com/SMB-M87/Kinetra-Lab/issues/763) | v0.3.0 | $1.51 | $1.51 | — | — | — | — / — | 23 |
| [Kinetra#752](https://github.com/SMB-M87/Kinetra/issues/752) | v0.3.0 | $1.51 | $1.51 | — | — | — | — / — | 19 |
| [Kinetra-Lab#876](https://github.com/SMB-M87/Kinetra-Lab/issues/876) | v0.3.0 | $1.51 | $1.51 | — | — | — | — / — | 18 |
| [Kinetra-Lab#824](https://github.com/SMB-M87/Kinetra-Lab/issues/824) | v0.3.0 | $1.50 | $1.50 | — | — | — | — / — | 19 |
| [Kinetra#328](https://github.com/SMB-M87/Kinetra/issues/328) | no milestone | $1.49 | $1.49 | — | — | — | — / — | 8 |
| [Kinetra-Lab#1229](https://github.com/SMB-M87/Kinetra-Lab/issues/1229) | v0.3.0 | $1.46 | — | — | — | $1.46 | — / — | 26 |
| [Kinetra#653](https://github.com/SMB-M87/Kinetra/issues/653) | v0.3.0 | $1.45 | $1.45 | — | — | — | — / — | 23 |
| [Kinetra#561](https://github.com/SMB-M87/Kinetra/issues/561) | no milestone | $1.43 | $1.43 | — | — | — | — / — | 22 |
| [Kinetra-Lab#989](https://github.com/SMB-M87/Kinetra-Lab/issues/989) | no milestone | $1.43 | $1.43 | — | — | — | — / — | 18 |
| [Kinetra#645](https://github.com/SMB-M87/Kinetra/issues/645) | no milestone | $1.41 | $1.41 | — | $0.00 | — | — / 0 | 17 |
| [Kinetra-Lab#734](https://github.com/SMB-M87/Kinetra-Lab/issues/734) | v0.3.0 | $1.40 | $1.40 | — | — | — | — / — | 21 |
| [Kinetra-Lab#891](https://github.com/SMB-M87/Kinetra-Lab/issues/891) | v0.3.0 | $1.38 | $1.38 | — | — | — | — / — | 15 |
| [Kinetra-Lab#866](https://github.com/SMB-M87/Kinetra-Lab/issues/866) | v0.3.0 | $1.38 | — | — | — | $1.38 | — / — | 10 |
| [Kinetra-Lab#1755](https://github.com/SMB-M87/Kinetra-Lab/issues/1755) | no milestone | $1.37 | $1.37 | — | — | — | — / — | 14 |
| [Kinetra-Lab#730](https://github.com/SMB-M87/Kinetra-Lab/issues/730) | v0.3.0 | $1.37 | $1.37 | — | — | — | — / — | 23 |
| [Kinetra#360](https://github.com/SMB-M87/Kinetra/issues/360) | no milestone | $1.32 | $1.32 | — | — | — | — / — | 12 |
| [Kinetra#633](https://github.com/SMB-M87/Kinetra/issues/633) | v0.3.0 | $1.26 | — | — | $1.26 | — | — / 1 | 13 |
| [Kinetra-Lab#719](https://github.com/SMB-M87/Kinetra-Lab/issues/719) | v0.3.0 | $1.26 | $1.26 | — | — | — | — / — | 15 |
| [Kinetra#566](https://github.com/SMB-M87/Kinetra/issues/566) | no milestone | $1.25 | $1.25 | — | — | — | — / — | 20 |
| [Kinetra#412](https://github.com/SMB-M87/Kinetra/issues/412) | no milestone | $1.24 | $1.24 | — | — | — | — / — | 5 |
| [Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/issues/693) | v0.3.0 | $1.24 | $1.24 | — | — | — | — / — | 15 |
| [Kinetra-Lab#1228](https://github.com/SMB-M87/Kinetra-Lab/issues/1228) | v0.3.0 | $1.23 | $0.64 | — | $0.60 | — | — / 0 | 10 |
| [Kinetra-Lab#1114](https://github.com/SMB-M87/Kinetra-Lab/issues/1114) | no milestone | $1.21 | $1.21 | — | — | — | — / — | 8 |
| [Kinetra-Lab#859](https://github.com/SMB-M87/Kinetra-Lab/issues/859) | v0.3.0 | $1.18 | $1.18 | — | — | — | — / — | 12 |
| [Kinetra-Lab#1401](https://github.com/SMB-M87/Kinetra-Lab/issues/1401) | v0.3.0 | $1.15 | $1.15 | — | — | — | — / — | 6 |
| [Kinetra-Lab#834](https://github.com/SMB-M87/Kinetra-Lab/issues/834) | v0.3.0 | $1.14 | $1.14 | — | — | — | — / — | 15 |
| [Kinetra-Lab#1351](https://github.com/SMB-M87/Kinetra-Lab/issues/1351) | no milestone | $1.10 | $1.10 | — | — | — | — / — | 12 |
| [Kinetra-Lab#966](https://github.com/SMB-M87/Kinetra-Lab/issues/966) | v0.3.0 | $1.09 | $1.09 | — | — | — | — / — | 5 |
| [Kinetra-Lab#811](https://github.com/SMB-M87/Kinetra-Lab/issues/811) | v0.3.0 | $1.07 | $1.07 | — | — | — | — / — | 6 |
| [Kinetra-Lab#1051](https://github.com/SMB-M87/Kinetra-Lab/issues/1051) | v0.3.0 | $1.05 | $1.05 | — | — | — | — / — | 7 |
| [Kinetra#728](https://github.com/SMB-M87/Kinetra/issues/728) | no milestone | $1.04 | $1.04 | — | — | — | — / — | 16 |
| [Kinetra#364](https://github.com/SMB-M87/Kinetra/issues/364) | no milestone | $1.04 | $1.04 | — | — | — | — / — | 13 |
| [Kinetra-Lab#948](https://github.com/SMB-M87/Kinetra-Lab/issues/948) | v0.3.0 | $1.02 | $1.02 | — | — | — | — / — | 11 |
| [Kinetra-Lab#1119](https://github.com/SMB-M87/Kinetra-Lab/issues/1119) | v0.3.0 | $1.01 | — | — | — | $1.01 | — / — | 5 |
| [Kinetra-Lab#1063](https://github.com/SMB-M87/Kinetra-Lab/issues/1063) | no milestone | $1.01 | $0.61 | — | $0.40 | — | — / 0 | 4 |
| [Kinetra#279](https://github.com/SMB-M87/Kinetra/issues/279) | v0.3.0 | $1.01 | $1.01 | — | — | — | — / — | 14 |
| [Kinetra#271](https://github.com/SMB-M87/Kinetra/issues/271) | v0.3.0 | $1.00 | $1.00 | — | — | — | — / — | 16 |
| [Kinetra-Lab#765](https://github.com/SMB-M87/Kinetra-Lab/issues/765) | no milestone | $0.98 | $0.98 | — | — | — | — / — | 10 |
| [Kinetra#917](https://github.com/SMB-M87/Kinetra/issues/917) | no milestone | $0.96 | $0.96 | — | — | — | — / — | 10 |
| [Kinetra#386](https://github.com/SMB-M87/Kinetra/issues/386) | no milestone | $0.95 | $0.95 | — | — | — | — / — | 12 |
| [Kinetra-Lab#887](https://github.com/SMB-M87/Kinetra-Lab/issues/887) | v0.3.0 | $0.95 | $0.95 | — | — | — | — / — | 12 |
| [Kinetra#394](https://github.com/SMB-M87/Kinetra/issues/394) | v0.3.0 | $0.94 | — | — | — | $0.94 | — / — | 9 |
| [Kinetra#629](https://github.com/SMB-M87/Kinetra/issues/629) | v0.3.0 | $0.93 | — | — | $0.93 | — | — / 1 | 10 |
| [Kinetra-Lab#927](https://github.com/SMB-M87/Kinetra-Lab/issues/927) | v0.3.0 | $0.92 | — | — | — | $0.92 | — / — | 8 |
| [Kinetra-Lab#776](https://github.com/SMB-M87/Kinetra-Lab/issues/776) | v0.3.0 | $0.85 | $0.85 | — | — | — | — / — | 11 |
| [Kinetra#382](https://github.com/SMB-M87/Kinetra/issues/382) | no milestone | $0.85 | $0.85 | — | — | — | — / — | 12 |
| [Kinetra-Lab#717](https://github.com/SMB-M87/Kinetra-Lab/issues/717) | v0.3.0 | $0.82 | $0.82 | — | — | — | — / — | 10 |
| [Kinetra#573](https://github.com/SMB-M87/Kinetra/issues/573) | no milestone | $0.82 | $0.82 | — | — | — | — / — | 5 |
| [Kinetra#295](https://github.com/SMB-M87/Kinetra/issues/295) | no milestone | $0.82 | $0.82 | — | — | — | — / — | 10 |
| [Kinetra#384](https://github.com/SMB-M87/Kinetra/issues/384) | no milestone | $0.80 | $0.80 | — | — | — | — / — | 9 |
| [Kinetra#522](https://github.com/SMB-M87/Kinetra/issues/522) | no milestone | $0.79 | $0.79 | — | — | — | — / — | 10 |
| [Kinetra-Lab#701](https://github.com/SMB-M87/Kinetra-Lab/issues/701) | v0.3.0 | $0.79 | $0.79 | — | — | $0.00 | — / — | 6 |
| [Kinetra-Lab#1242](https://github.com/SMB-M87/Kinetra-Lab/issues/1242) | no milestone | $0.78 | — | — | — | $0.78 | — / — | 17 |
| [Kinetra#377](https://github.com/SMB-M87/Kinetra/issues/377) | v0.3.0 | $0.78 | $0.78 | — | — | — | — / — | 9 |
| [Kinetra#396](https://github.com/SMB-M87/Kinetra/issues/396) | v0.3.0 | $0.77 | $0.77 | — | — | — | — / — | 8 |
| [Kinetra#686](https://github.com/SMB-M87/Kinetra/issues/686) | no milestone | $0.77 | — | — | $0.77 | — | — / 0 | 7 |
| [Kinetra#308](https://github.com/SMB-M87/Kinetra/issues/308) | v0.3.0 | $0.75 | $0.75 | — | — | — | — / — | 7 |
| [Kinetra-Lab#884](https://github.com/SMB-M87/Kinetra-Lab/issues/884) | no milestone | $0.75 | $0.75 | — | — | — | — / — | 4 |
| [Kinetra-Lab#1334](https://github.com/SMB-M87/Kinetra-Lab/issues/1334) | v0.3.0 | $0.74 | — | — | $0.74 | — | — / 0 | 6 |
| [Kinetra#546](https://github.com/SMB-M87/Kinetra/issues/546) | v0.3.0 | $0.74 | — | — | $0.74 | — | — / 0 | 8 |
| [Kinetra-Lab#933](https://github.com/SMB-M87/Kinetra-Lab/issues/933) | v0.3.0 | $0.74 | $0.74 | — | — | — | — / — | 7 |
| [Kinetra#291](https://github.com/SMB-M87/Kinetra/issues/291) | no milestone | $0.73 | $0.73 | — | — | — | — / — | 10 |
| [Kinetra#342](https://github.com/SMB-M87/Kinetra/issues/342) | no milestone | $0.73 | $0.73 | — | — | — | — / — | 11 |
| [Kinetra-Lab#1720](https://github.com/SMB-M87/Kinetra-Lab/issues/1720) | no milestone | $0.72 | $0.72 | — | — | — | — / — | 5 |
| [Kinetra-Lab#840](https://github.com/SMB-M87/Kinetra-Lab/issues/840) | v0.3.0 | $0.71 | $0.71 | — | — | — | — / — | 10 |
| [Kinetra#569](https://github.com/SMB-M87/Kinetra/issues/569) | no milestone | $0.70 | $0.70 | — | — | — | — / — | 8 |
| [Kinetra-Lab#1007](https://github.com/SMB-M87/Kinetra-Lab/issues/1007) | no milestone | $0.67 | — | — | — | $0.67 | — / — | 9 |
| [Kinetra#286](https://github.com/SMB-M87/Kinetra/issues/286) | v0.3.0 | $0.67 | $0.67 | — | — | — | — / — | 10 |
| [Kinetra#570](https://github.com/SMB-M87/Kinetra/issues/570) | no milestone | $0.66 | $0.66 | — | — | — | — / — | 17 |
| [Kinetra#458](https://github.com/SMB-M87/Kinetra/issues/458) | no milestone | $0.66 | $0.66 | — | — | — | — / — | 6 |
| [Kinetra-Lab#925](https://github.com/SMB-M87/Kinetra-Lab/issues/925) | v0.3.0 | $0.65 | — | — | — | $0.65 | — / — | 6 |
| [Kinetra-Lab#477](https://github.com/SMB-M87/Kinetra-Lab/issues/477) | v0.3.0 | $0.64 | — | — | — | $0.64 | — / — | 11 |
| [Kinetra#560](https://github.com/SMB-M87/Kinetra/issues/560) | no milestone | $0.63 | $0.63 | — | — | — | — / — | 11 |
| [Kinetra#406](https://github.com/SMB-M87/Kinetra/issues/406) | v0.3.0 | $0.63 | $0.63 | — | — | — | — / — | 5 |
| [Kinetra#283](https://github.com/SMB-M87/Kinetra/issues/283) | v0.3.0 | $0.63 | $0.63 | — | — | — | — / — | 6 |
| [Kinetra#277](https://github.com/SMB-M87/Kinetra/issues/277) | v0.3.0 | $0.63 | $0.63 | — | — | — | — / — | 7 |
| [Kinetra-Lab#742](https://github.com/SMB-M87/Kinetra-Lab/issues/742) | v0.3.0 | $0.62 | $0.62 | — | — | — | — / — | 6 |
| [Kinetra#303](https://github.com/SMB-M87/Kinetra/issues/303) | v0.3.0 | $0.62 | $0.62 | — | — | — | — / — | 6 |
| [Kinetra#327](https://github.com/SMB-M87/Kinetra/issues/327) | no milestone | $0.61 | $0.61 | — | — | — | — / — | 6 |
| [Kinetra#349](https://github.com/SMB-M87/Kinetra/issues/349) | v0.3.0 | $0.61 | $0.61 | — | — | — | — / — | 8 |
| [Kinetra#269](https://github.com/SMB-M87/Kinetra/issues/269) | v0.3.0 | $0.61 | $0.61 | — | — | — | — / — | 7 |
| [Kinetra#656](https://github.com/SMB-M87/Kinetra/issues/656) | v0.3.0 | $0.60 | — | — | — | $0.60 | — / — | 7 |
| [Kinetra-Lab#725](https://github.com/SMB-M87/Kinetra-Lab/issues/725) | v0.3.0 | $0.58 | $0.58 | — | — | — | — / — | 6 |
| [Kinetra#281](https://github.com/SMB-M87/Kinetra/issues/281) | v0.3.0 | $0.53 | $0.53 | — | — | — | — / — | 7 |
| [Kinetra#568](https://github.com/SMB-M87/Kinetra/issues/568) | v0.3.0 | $0.53 | $0.53 | — | — | — | — / — | 7 |
| [Kinetra#481](https://github.com/SMB-M87/Kinetra/issues/481) | v0.3.0 | $0.49 | $0.00 | — | $0.49 | — | — / 0 | 3 |
| [Kinetra#799](https://github.com/SMB-M87/Kinetra/issues/799) | no milestone | $0.48 | — | — | $0.48 | — | — / 0 | 5 |
| [Kinetra#650](https://github.com/SMB-M87/Kinetra/issues/650) | v0.3.0 | $0.46 | — | — | — | $0.46 | — / — | 11 |
| [Kinetra#326](https://github.com/SMB-M87/Kinetra/issues/326) | v0.3.0 | $0.45 | $0.45 | — | — | — | — / — | 4 |
| [Kinetra-Lab#1196](https://github.com/SMB-M87/Kinetra-Lab/issues/1196) | no milestone | $0.43 | — | — | $0.43 | — | — / 3 | 3 |
| [Kinetra#865](https://github.com/SMB-M87/Kinetra/issues/865) | no milestone | $0.42 | $0.42 | — | — | — | — / — | 0 |
| [Kinetra-Lab#960](https://github.com/SMB-M87/Kinetra-Lab/issues/960) | v0.3.0 | $0.33 | $0.33 | — | — | — | — / — | 3 |
| [Kinetra-Lab#713](https://github.com/SMB-M87/Kinetra-Lab/issues/713) | v0.3.0 | $0.18 | — | — | — | $0.18 | — / — | 1 |
| [Kinetra-Lab#1078](https://github.com/SMB-M87/Kinetra-Lab/issues/1078) | no milestone | $0.15 | $0.15 | — | — | — | — / — | 1 |
| [Kinetra#601](https://github.com/SMB-M87/Kinetra/issues/601) | v0.3.0 | $0.11 | $0.11 | — | — | — | — / — | 1 |
| [Kinetra-Lab#818](https://github.com/SMB-M87/Kinetra-Lab/issues/818) | no milestone | $0.01 | $0.01 | — | — | — | — / — | 0 |
| [Kinetra#861](https://github.com/SMB-M87/Kinetra/issues/861) | no milestone | $0.01 | $0.01 | — | — | — | — / — | 0 |
| [Kinetra#931](https://github.com/SMB-M87/Kinetra/issues/931) | no milestone | $0.01 | $0.01 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1699](https://github.com/SMB-M87/Kinetra-Lab/issues/1699) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1089](https://github.com/SMB-M87/Kinetra-Lab/issues/1089) | no milestone | $0.00 | — | $0.00 | — | — | 0 / — | 0 |
| [Kinetra#266](https://github.com/SMB-M87/Kinetra/issues/266) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#707](https://github.com/SMB-M87/Kinetra-Lab/issues/707) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#714](https://github.com/SMB-M87/Kinetra-Lab/issues/714) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#715](https://github.com/SMB-M87/Kinetra-Lab/issues/715) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#276](https://github.com/SMB-M87/Kinetra/issues/276) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#278](https://github.com/SMB-M87/Kinetra/issues/278) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#790](https://github.com/SMB-M87/Kinetra-Lab/issues/790) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#376](https://github.com/SMB-M87/Kinetra/issues/376) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#410](https://github.com/SMB-M87/Kinetra/issues/410) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#414](https://github.com/SMB-M87/Kinetra/issues/414) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#990](https://github.com/SMB-M87/Kinetra-Lab/issues/990) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#423](https://github.com/SMB-M87/Kinetra/issues/423) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#424](https://github.com/SMB-M87/Kinetra/issues/424) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#425](https://github.com/SMB-M87/Kinetra/issues/425) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#426](https://github.com/SMB-M87/Kinetra/issues/426) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#427](https://github.com/SMB-M87/Kinetra/issues/427) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#422](https://github.com/SMB-M87/Kinetra/issues/422) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1001](https://github.com/SMB-M87/Kinetra-Lab/issues/1001) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1002](https://github.com/SMB-M87/Kinetra-Lab/issues/1002) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1003](https://github.com/SMB-M87/Kinetra-Lab/issues/1003) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#387](https://github.com/SMB-M87/Kinetra/issues/387) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#429](https://github.com/SMB-M87/Kinetra/issues/429) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#430](https://github.com/SMB-M87/Kinetra/issues/430) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#431](https://github.com/SMB-M87/Kinetra/issues/431) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#432](https://github.com/SMB-M87/Kinetra/issues/432) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#433](https://github.com/SMB-M87/Kinetra/issues/433) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#434](https://github.com/SMB-M87/Kinetra/issues/434) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#435](https://github.com/SMB-M87/Kinetra/issues/435) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#436](https://github.com/SMB-M87/Kinetra/issues/436) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#437](https://github.com/SMB-M87/Kinetra/issues/437) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#438](https://github.com/SMB-M87/Kinetra/issues/438) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#439](https://github.com/SMB-M87/Kinetra/issues/439) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#441](https://github.com/SMB-M87/Kinetra/issues/441) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#444](https://github.com/SMB-M87/Kinetra/issues/444) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#445](https://github.com/SMB-M87/Kinetra/issues/445) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#446](https://github.com/SMB-M87/Kinetra/issues/446) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#448](https://github.com/SMB-M87/Kinetra/issues/448) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#449](https://github.com/SMB-M87/Kinetra/issues/449) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#721](https://github.com/SMB-M87/Kinetra-Lab/issues/721) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#894](https://github.com/SMB-M87/Kinetra-Lab/issues/894) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#946](https://github.com/SMB-M87/Kinetra-Lab/issues/946) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1013](https://github.com/SMB-M87/Kinetra-Lab/issues/1013) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#479](https://github.com/SMB-M87/Kinetra/issues/479) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#484](https://github.com/SMB-M87/Kinetra/issues/484) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#498](https://github.com/SMB-M87/Kinetra/issues/498) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#554](https://github.com/SMB-M87/Kinetra/issues/554) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#231](https://github.com/SMB-M87/Kinetra/issues/231) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1131](https://github.com/SMB-M87/Kinetra-Lab/issues/1131) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1136](https://github.com/SMB-M87/Kinetra-Lab/issues/1136) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#607](https://github.com/SMB-M87/Kinetra/issues/607) | no milestone | $0.00 | $0.00 | — | $0.00 | — | — / 0 | 0 |
| [Kinetra-Lab#495](https://github.com/SMB-M87/Kinetra-Lab/issues/495) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#358](https://github.com/SMB-M87/Kinetra/issues/358) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1189](https://github.com/SMB-M87/Kinetra-Lab/issues/1189) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1191](https://github.com/SMB-M87/Kinetra-Lab/issues/1191) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1230](https://github.com/SMB-M87/Kinetra-Lab/issues/1230) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#651](https://github.com/SMB-M87/Kinetra/issues/651) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#652](https://github.com/SMB-M87/Kinetra/issues/652) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#670](https://github.com/SMB-M87/Kinetra/issues/670) | v0.3.0 | $0.00 | $0.00 | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1185](https://github.com/SMB-M87/Kinetra-Lab/issues/1185) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1237](https://github.com/SMB-M87/Kinetra-Lab/issues/1237) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#492](https://github.com/SMB-M87/Kinetra-Lab/issues/492) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#497](https://github.com/SMB-M87/Kinetra-Lab/issues/497) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#503](https://github.com/SMB-M87/Kinetra-Lab/issues/503) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#530](https://github.com/SMB-M87/Kinetra-Lab/issues/530) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1262](https://github.com/SMB-M87/Kinetra-Lab/issues/1262) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1263](https://github.com/SMB-M87/Kinetra-Lab/issues/1263) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1264](https://github.com/SMB-M87/Kinetra-Lab/issues/1264) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1265](https://github.com/SMB-M87/Kinetra-Lab/issues/1265) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1266](https://github.com/SMB-M87/Kinetra-Lab/issues/1266) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1267](https://github.com/SMB-M87/Kinetra-Lab/issues/1267) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1268](https://github.com/SMB-M87/Kinetra-Lab/issues/1268) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#675](https://github.com/SMB-M87/Kinetra/issues/675) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#676](https://github.com/SMB-M87/Kinetra/issues/676) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1274](https://github.com/SMB-M87/Kinetra-Lab/issues/1274) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1275](https://github.com/SMB-M87/Kinetra-Lab/issues/1275) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1276](https://github.com/SMB-M87/Kinetra-Lab/issues/1276) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1277](https://github.com/SMB-M87/Kinetra-Lab/issues/1277) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1278](https://github.com/SMB-M87/Kinetra-Lab/issues/1278) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1279](https://github.com/SMB-M87/Kinetra-Lab/issues/1279) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1280](https://github.com/SMB-M87/Kinetra-Lab/issues/1280) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1281](https://github.com/SMB-M87/Kinetra-Lab/issues/1281) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1282](https://github.com/SMB-M87/Kinetra-Lab/issues/1282) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1283](https://github.com/SMB-M87/Kinetra-Lab/issues/1283) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1284](https://github.com/SMB-M87/Kinetra-Lab/issues/1284) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#679](https://github.com/SMB-M87/Kinetra/issues/679) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#680](https://github.com/SMB-M87/Kinetra/issues/680) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#681](https://github.com/SMB-M87/Kinetra/issues/681) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#682](https://github.com/SMB-M87/Kinetra/issues/682) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#683](https://github.com/SMB-M87/Kinetra/issues/683) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#684](https://github.com/SMB-M87/Kinetra/issues/684) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#685](https://github.com/SMB-M87/Kinetra/issues/685) | v0.3.0 | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#371](https://github.com/SMB-M87/Kinetra/issues/371) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#707](https://github.com/SMB-M87/Kinetra/issues/707) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#741](https://github.com/SMB-M87/Kinetra/issues/741) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#751](https://github.com/SMB-M87/Kinetra/issues/751) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#498](https://github.com/SMB-M87/Kinetra-Lab/issues/498) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#945](https://github.com/SMB-M87/Kinetra-Lab/issues/945) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1346](https://github.com/SMB-M87/Kinetra-Lab/issues/1346) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1205](https://github.com/SMB-M87/Kinetra-Lab/issues/1205) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1198](https://github.com/SMB-M87/Kinetra-Lab/issues/1198) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1148](https://github.com/SMB-M87/Kinetra-Lab/issues/1148) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1411](https://github.com/SMB-M87/Kinetra-Lab/issues/1411) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#834](https://github.com/SMB-M87/Kinetra/issues/834) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#883](https://github.com/SMB-M87/Kinetra/issues/883) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#884](https://github.com/SMB-M87/Kinetra/issues/884) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1552](https://github.com/SMB-M87/Kinetra-Lab/issues/1552) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra#890](https://github.com/SMB-M87/Kinetra/issues/890) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
| [Kinetra-Lab#1537](https://github.com/SMB-M87/Kinetra-Lab/issues/1537) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1768](https://github.com/SMB-M87/Kinetra-Lab/issues/1768) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#956](https://github.com/SMB-M87/Kinetra/issues/956) | no milestone | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra#955](https://github.com/SMB-M87/Kinetra/issues/955) | v0.3.0 | $0.00 | — | — | — | $0.00 | — / — | 0 |
| [Kinetra-Lab#1619](https://github.com/SMB-M87/Kinetra-Lab/issues/1619) | no milestone | $0.00 | $0.00 | — | — | — | — / — | 0 |
