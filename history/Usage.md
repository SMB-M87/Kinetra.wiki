# Usage

What the agents' work on Kinetra and Kinetra-Lab cost, next to the share of the user's limits it used. The [usage ledger workflow](https://github.com/SMB-M87/Kinetra/blob/main/.github/workflows/usage.yml) writes this page from the hidden usage blocks under every effort line ([how](https://github.com/SMB-M87/Kinetra/wiki/Github#the-usage-ledger)); an edit here is lost at the next run.

Collected at 2026-12-10T14:38:52Z: 75 post blocks from 48 sessions, 13 limit points. The data is `usage/ledger.jsonl` in this wiki's repository: `git clone https://github.com/SMB-M87/Kinetra.wiki.git`.

## The ratio

**1% of the weekly limit ≈ $10.89 ≈ 138 pages written.** That is 0.092% of the week per dollar and 0.73% per 100 pages, fitted over 11 windows between 13 limit points ($163.28 spent in them).

*Caveat:* the user's percentage covers all their Claude use, also outside these repositories, so the ratio is an upper bound on what this work costs of the limit until many points agree.

## Limit points

```mermaid
xychart-beta
    title "Weekly limit used against dollars spent"
    x-axis "Spent so far ($)" ["0", "0", "69", "87", "87", "95", "98", "128", "136", "140", "152", "167", "194"]
    y-axis "Week %" 0 --> 100
    line [92, 93, 94, 95, 95, 96, 97, 4, 5, 7, 7, 10, 14]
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

## Per sprint

| Sprint | Spent | Pages written | Read |
|---|---|---|---|
| no milestone | $127.04 | 1,645 | 378.3M |
| v0.3.0 | $66.62 | 861 | 194.2M |

## Per worker

| Session | Posted on | Spent | Pages written |
|---|---|---|---|
| `session_01X7aQDGP7U7P4r5XkD1peUk` | [Kinetra#285](https://github.com/SMB-M87/Kinetra/issues/285) | $12.77 | 202 |
| `session_01X7aQDF46CT5fPVzJyAQjRW` | [Kinetra#311](https://github.com/SMB-M87/Kinetra/issues/311), [Kinetra#319](https://github.com/SMB-M87/Kinetra/issues/319), [Kinetra-Lab#701](https://github.com/SMB-M87/Kinetra-Lab/issues/701) | $9.21 | 63 |
| `session_01X7aQDC2gnZBbzqAfT5PDkL` | [Kinetra-Lab#744](https://github.com/SMB-M87/Kinetra-Lab/issues/744) | $6.78 | 69 |
| `session_01X7aQDCny4ZdYHPQWwR8Uub` | [Kinetra-Lab#745](https://github.com/SMB-M87/Kinetra-Lab/issues/745) | $6.27 | 64 |
| `session_01X7aQDFaQ6Kcy8zJdsLuhHf` | [Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/issues/718) | $5.80 | 64 |
| `session_01X7aQDFSjEiC485M9paxGFN` | [Kinetra#312](https://github.com/SMB-M87/Kinetra/issues/312) | $4.00 | 67 |
| `session_01X7aQDCt3urpdhGqvW7f2sJ` | [Kinetra#317](https://github.com/SMB-M87/Kinetra/issues/317) | $4.00 | 51 |
| `session_01X7aQDDuKpce5LCrJDBKL3i` | [Kinetra-Lab#743](https://github.com/SMB-M87/Kinetra-Lab/issues/743) | $3.55 | 34 |
| `session_01X7aQDFg1SyDkmEqM686kaf` | [Kinetra#270](https://github.com/SMB-M87/Kinetra/issues/270), [Kinetra-Lab#707](https://github.com/SMB-M87/Kinetra-Lab/issues/707) | $3.48 | 57 |
| `session_01X7aQDFhTWQ9CHuzdzVqyyZ` | [Kinetra#310](https://github.com/SMB-M87/Kinetra/issues/310) | $3.47 | 61 |
| `session_01X7aQDDAwucKteiXn9C4QMJ` | [Kinetra#293](https://github.com/SMB-M87/Kinetra/issues/293) | $3.39 | 60 |
| `session_01X7aQDDA8nnEH4ZbaAQBcvM` | [Kinetra#315](https://github.com/SMB-M87/Kinetra/issues/315) | $3.39 | 69 |
| `session_01X7aQDEnT7rVijkJzcQ7Z9g` | [Kinetra#313](https://github.com/SMB-M87/Kinetra/issues/313) | $3.32 | 52 |
| `session_01X7aQDGcJiXuJaBDVeA5gJG` | [Kinetra#275](https://github.com/SMB-M87/Kinetra/issues/275) | $2.66 | 47 |
| `session_01X7aQDDQQmzNzWrACKiE1o8` | [Kinetra#264](https://github.com/SMB-M87/Kinetra/issues/264) | $2.61 | 37 |
| `session_01X7aQDC3RgXE9SQxMFJEaUX` | [Kinetra#314](https://github.com/SMB-M87/Kinetra/issues/314) | $2.60 | 37 |
| `session_01X7aQDDGxK42BTW4xLLX92D` | [Kinetra#265](https://github.com/SMB-M87/Kinetra/issues/265) | $2.55 | 59 |
| `session_01X7aQDCYAKVMv3Vq9Bgcyqf` | [Kinetra#309](https://github.com/SMB-M87/Kinetra/issues/309) | $2.40 | 41 |
| `session_01X7aQDGZ3Wvdujm8EEu5T2x` | [Kinetra#304](https://github.com/SMB-M87/Kinetra/issues/304) | $2.19 | 26 |
| `session_01X7aQDFegpPUU11eBwzyVKF` | [Kinetra#299](https://github.com/SMB-M87/Kinetra/issues/299) | $2.11 | 22 |
| `session_01X7aQDEZqamPmGFE3FGoBny` | [Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/issues/731) | $2.05 | 25 |
| `session_01X7aQDFLhbRxjMhyAVUP1Wi` | [Kinetra#288](https://github.com/SMB-M87/Kinetra/issues/288) | $2.03 | 45 |
| `session_01X7aQDEJ15rVYPzo7nZ7jja` | [Kinetra#298](https://github.com/SMB-M87/Kinetra/issues/298) | $1.95 | 32 |
| `session_01X7aQDC4EJcffEesW6fELM8` | [Kinetra#305](https://github.com/SMB-M87/Kinetra/issues/305) | $1.90 | 25 |
| `session_01X7aQDGFLAEUmEhmQkUmcnN` | [Kinetra#316](https://github.com/SMB-M87/Kinetra/issues/316) | $1.71 | 21 |
| `session_01X7aQDChPCgMdKWtjEBXwTL` | [Kinetra#274](https://github.com/SMB-M87/Kinetra/issues/274) | $1.60 | 20 |
| `session_01X7aQDEHkxLbqVFDxjcDVE9` | [Kinetra#318](https://github.com/SMB-M87/Kinetra/issues/318) | $1.54 | 17 |
| `session_01X7aQDFmGx9cQyVdCno9qZa` | [Kinetra-Lab#734](https://github.com/SMB-M87/Kinetra-Lab/issues/734) | $1.40 | 21 |
| `session_01X7aQDCQsnR9w1VD2zGbCe8` | [Kinetra-Lab#730](https://github.com/SMB-M87/Kinetra-Lab/issues/730) | $1.37 | 23 |
| `session_01X7aQDGSgnaDwfUJuSaYgtW` | [Kinetra-Lab#719](https://github.com/SMB-M87/Kinetra-Lab/issues/719) | $1.26 | 15 |
| `session_01X7aQDFa9E91GudWYN5DEor` | [Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/issues/693) | $1.24 | 15 |
| `session_01X7aQDE4YDpBRvUrWVR5eHe` | [Kinetra#279](https://github.com/SMB-M87/Kinetra/issues/279) | $1.01 | 14 |
| `session_01X7aQDGQVpaF4M8DHzr4YXo` | [Kinetra#271](https://github.com/SMB-M87/Kinetra/issues/271) | $1.00 | 16 |
| `session_01X7aQDGBgdkwD3rpbq1Kumj` | [Kinetra-Lab#717](https://github.com/SMB-M87/Kinetra-Lab/issues/717) | $0.82 | 10 |
| `session_01X7aQDGaycK8UuQDesdMb3v` | [Kinetra#295](https://github.com/SMB-M87/Kinetra/issues/295) | $0.82 | 10 |
| `session_01X7aQDELZNrnxs8fFmDmqP2` | [Kinetra#308](https://github.com/SMB-M87/Kinetra/issues/308) | $0.75 | 7 |
| `session_01X7aQDGKSiV1x3Nmft6vb5m` | [Kinetra#291](https://github.com/SMB-M87/Kinetra/issues/291) | $0.73 | 10 |
| `session_01X7aQDCZFJmNkdZPLX6snAY` | [Kinetra#286](https://github.com/SMB-M87/Kinetra/issues/286) | $0.67 | 10 |
| `session_01X7aQDFmVbLARDEfWvFzx1D` | [Kinetra#283](https://github.com/SMB-M87/Kinetra/issues/283) | $0.63 | 6 |
| `session_01X7aQDFpRx5qc8yGrdzogxa` | [Kinetra#277](https://github.com/SMB-M87/Kinetra/issues/277) | $0.63 | 7 |
| `session_01X7aQDG5tPPJvtocnvqEgpk` | [Kinetra-Lab#742](https://github.com/SMB-M87/Kinetra-Lab/issues/742) | $0.62 | 6 |
| `session_01X7aQDG2cRp7ejVCD4zCSXK` | [Kinetra#303](https://github.com/SMB-M87/Kinetra/issues/303) | $0.62 | 6 |
| `session_01X7aQDCuUUWFrb6qVNTh4zt` | [Kinetra#269](https://github.com/SMB-M87/Kinetra/issues/269) | $0.61 | 7 |
| `session_01X7aQDEUyeBUY8AEFW97R7b` | [Kinetra-Lab#725](https://github.com/SMB-M87/Kinetra-Lab/issues/725) | $0.58 | 6 |
| `session_01X7aQDEUJCteg3GT2reoqAG` | [Kinetra#281](https://github.com/SMB-M87/Kinetra/issues/281) | $0.53 | 7 |

## Per pull request or issue

| Where | Sprint | Spent | Pages written |
|---|---|---|---|
| [Kinetra#262](https://github.com/SMB-M87/Kinetra/issues/262) | no milestone | $58.86 | 688 |
| [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | v0.3.0 | $16.63 | 227 |
| [Kinetra#285](https://github.com/SMB-M87/Kinetra/issues/285) | no milestone | $14.87 | 224 |
| [Kinetra-Lab#744](https://github.com/SMB-M87/Kinetra-Lab/issues/744) | v0.3.0 | $6.78 | 69 |
| [Kinetra#319](https://github.com/SMB-M87/Kinetra/issues/319) | no milestone | $6.54 | 41 |
| [Kinetra-Lab#745](https://github.com/SMB-M87/Kinetra-Lab/issues/745) | no milestone | $6.27 | 64 |
| [Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/issues/718) | v0.3.0 | $5.80 | 64 |
| [Kinetra#312](https://github.com/SMB-M87/Kinetra/issues/312) | no milestone | $4.00 | 67 |
| [Kinetra#317](https://github.com/SMB-M87/Kinetra/issues/317) | no milestone | $4.00 | 51 |
| [Kinetra#264](https://github.com/SMB-M87/Kinetra/issues/264) | no milestone | $3.89 | 43 |
| [Kinetra-Lab#743](https://github.com/SMB-M87/Kinetra-Lab/issues/743) | v0.3.0 | $3.55 | 34 |
| [Kinetra#270](https://github.com/SMB-M87/Kinetra/issues/270) | v0.3.0 | $3.48 | 57 |
| [Kinetra#310](https://github.com/SMB-M87/Kinetra/issues/310) | no milestone | $3.47 | 61 |
| [Kinetra#293](https://github.com/SMB-M87/Kinetra/issues/293) | no milestone | $3.39 | 60 |
| [Kinetra#315](https://github.com/SMB-M87/Kinetra/issues/315) | no milestone | $3.39 | 69 |
| [Kinetra#313](https://github.com/SMB-M87/Kinetra/issues/313) | no milestone | $3.32 | 52 |
| [Kinetra#275](https://github.com/SMB-M87/Kinetra/issues/275) | v0.3.0 | $2.66 | 47 |
| [Kinetra#314](https://github.com/SMB-M87/Kinetra/issues/314) | no milestone | $2.60 | 37 |
| [Kinetra#265](https://github.com/SMB-M87/Kinetra/issues/265) | no milestone | $2.55 | 59 |
| [Kinetra#309](https://github.com/SMB-M87/Kinetra/issues/309) | no milestone | $2.40 | 41 |
| [Kinetra#304](https://github.com/SMB-M87/Kinetra/issues/304) | v0.3.0 | $2.19 | 26 |
| [Kinetra#299](https://github.com/SMB-M87/Kinetra/issues/299) | no milestone | $2.11 | 22 |
| [Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/issues/731) | v0.3.0 | $2.05 | 25 |
| [Kinetra#288](https://github.com/SMB-M87/Kinetra/issues/288) | v0.3.0 | $2.03 | 45 |
| [Kinetra#298](https://github.com/SMB-M87/Kinetra/issues/298) | no milestone | $1.95 | 32 |
| [Kinetra#305](https://github.com/SMB-M87/Kinetra/issues/305) | v0.3.0 | $1.90 | 25 |
| [Kinetra#311](https://github.com/SMB-M87/Kinetra/issues/311) | no milestone | $1.87 | 17 |
| [Kinetra#316](https://github.com/SMB-M87/Kinetra/issues/316) | v0.3.0 | $1.71 | 21 |
| [Kinetra#274](https://github.com/SMB-M87/Kinetra/issues/274) | v0.3.0 | $1.60 | 20 |
| [Kinetra#318](https://github.com/SMB-M87/Kinetra/issues/318) | v0.3.0 | $1.54 | 17 |
| [Kinetra-Lab#734](https://github.com/SMB-M87/Kinetra-Lab/issues/734) | v0.3.0 | $1.40 | 21 |
| [Kinetra-Lab#730](https://github.com/SMB-M87/Kinetra-Lab/issues/730) | v0.3.0 | $1.37 | 23 |
| [Kinetra-Lab#719](https://github.com/SMB-M87/Kinetra-Lab/issues/719) | v0.3.0 | $1.26 | 15 |
| [Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/issues/693) | v0.3.0 | $1.24 | 15 |
| [Kinetra#279](https://github.com/SMB-M87/Kinetra/issues/279) | v0.3.0 | $1.01 | 14 |
| [Kinetra#271](https://github.com/SMB-M87/Kinetra/issues/271) | v0.3.0 | $1.00 | 16 |
| [Kinetra-Lab#717](https://github.com/SMB-M87/Kinetra-Lab/issues/717) | v0.3.0 | $0.82 | 10 |
| [Kinetra#295](https://github.com/SMB-M87/Kinetra/issues/295) | no milestone | $0.82 | 10 |
| [Kinetra-Lab#701](https://github.com/SMB-M87/Kinetra-Lab/issues/701) | v0.3.0 | $0.79 | 6 |
| [Kinetra#308](https://github.com/SMB-M87/Kinetra/issues/308) | v0.3.0 | $0.75 | 7 |
| [Kinetra#291](https://github.com/SMB-M87/Kinetra/issues/291) | no milestone | $0.73 | 10 |
| [Kinetra#286](https://github.com/SMB-M87/Kinetra/issues/286) | v0.3.0 | $0.67 | 10 |
| [Kinetra#283](https://github.com/SMB-M87/Kinetra/issues/283) | v0.3.0 | $0.63 | 6 |
| [Kinetra#277](https://github.com/SMB-M87/Kinetra/issues/277) | v0.3.0 | $0.63 | 7 |
| [Kinetra-Lab#742](https://github.com/SMB-M87/Kinetra-Lab/issues/742) | v0.3.0 | $0.62 | 6 |
| [Kinetra#303](https://github.com/SMB-M87/Kinetra/issues/303) | v0.3.0 | $0.62 | 6 |
| [Kinetra#269](https://github.com/SMB-M87/Kinetra/issues/269) | v0.3.0 | $0.61 | 7 |
| [Kinetra-Lab#725](https://github.com/SMB-M87/Kinetra-Lab/issues/725) | v0.3.0 | $0.58 | 6 |
| [Kinetra#281](https://github.com/SMB-M87/Kinetra/issues/281) | v0.3.0 | $0.53 | 7 |
| [Kinetra-Lab#713](https://github.com/SMB-M87/Kinetra-Lab/issues/713) | v0.3.0 | $0.18 | 1 |
| [Kinetra#266](https://github.com/SMB-M87/Kinetra/issues/266) | v0.3.0 | $0.00 | 0 |
| [Kinetra-Lab#707](https://github.com/SMB-M87/Kinetra-Lab/issues/707) | no milestone | $0.00 | 0 |
| [Kinetra-Lab#714](https://github.com/SMB-M87/Kinetra-Lab/issues/714) | v0.3.0 | $0.00 | 0 |
| [Kinetra-Lab#715](https://github.com/SMB-M87/Kinetra-Lab/issues/715) | v0.3.0 | $0.00 | 0 |
| [Kinetra#276](https://github.com/SMB-M87/Kinetra/issues/276) | v0.3.0 | $0.00 | 0 |
| [Kinetra#278](https://github.com/SMB-M87/Kinetra/issues/278) | v0.3.0 | $0.00 | 0 |
