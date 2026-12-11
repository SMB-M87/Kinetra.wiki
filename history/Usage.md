# Usage

What the agents' work on Kinetra and Kinetra-Lab cost, next to the share of the user's limits it used. The [usage ledger workflow](https://github.com/SMB-M87/Kinetra/blob/main/.github/workflows/usage.yml) writes this page from the hidden usage blocks under every effort line ([how](https://github.com/SMB-M87/Kinetra/wiki/Github#the-usage-ledger)); an edit here is lost at the next run.

Collected at 2026-12-11T09:19:16Z: 132 post blocks from 88 sessions, 16 limit points. The data is `usage/ledger.jsonl` in this wiki's repository: `git clone https://github.com/SMB-M87/Kinetra.wiki.git`.

## The ratio

**1% of the weekly limit ≈ $4.33 ≈ 55 pages written.** That is 0.231% of the week per dollar and 1.83% per 100 pages, fitted over 13 windows between 16 limit points ($181.68 spent in them).

*Caveat:* the user's percentage covers all their Claude use, also outside these repositories, so the ratio is an upper bound on what this work costs of the limit until many points agree.

## Limit points

```mermaid
xychart-beta
    title "Weekly limit used against dollars spent"
    x-axis "Spent so far ($)" ["0", "0", "69", "87", "87", "95", "98", "128", "136", "140", "152", "167", "194", "212", "212", "212"]
    y-axis "Week %" 0 --> 100
    line [92, 93, 94, 95, 95, 96, 97, 4, 5, 7, 7, 10, 14, 41, 41, 0]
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

## Per sprint

| Sprint | Spent | Pages written | Read |
|---|---|---|---|
| no milestone | $301.38 | 3,875 | 911.0M |
| v0.3.0 | $151.81 | 1,899 | 451.2M |

## Per worker

| Session | Posted on | Spent | Pages written |
|---|---|---|---|
| `session_01PNJvEpePRtrvQRDkG2wvry` | [Kinetra-Lab#779](https://github.com/SMB-M87/Kinetra-Lab/issues/779) | $15.68 | 180 |
| `session_01X7aQDD4deV1qXUMzMjweqb` | [Kinetra-Lab#748](https://github.com/SMB-M87/Kinetra-Lab/issues/748) | $14.36 | 175 |
| `session_01PNJvEmBTMUdwi7DvdsHxah` | [Kinetra-Lab#782](https://github.com/SMB-M87/Kinetra-Lab/issues/782) | $14.09 | 184 |
| `session_01PNJvEmnXVijD7fTCPTUp3k` | [Kinetra-Lab#797](https://github.com/SMB-M87/Kinetra-Lab/issues/797) | $12.96 | 174 |
| `session_01X7aQDGP7U7P4r5XkD1peUk` | [Kinetra#285](https://github.com/SMB-M87/Kinetra/issues/285) | $12.77 | 202 |
| `session_01PNJvEpuuLKVWgxxvx245tn` | [Kinetra-Lab#771](https://github.com/SMB-M87/Kinetra-Lab/issues/771) | $12.57 | 176 |
| `session_01PNJvEpqomav2kzEXnVwniK` | [Kinetra-Lab#788](https://github.com/SMB-M87/Kinetra-Lab/issues/788), [Kinetra-Lab#789](https://github.com/SMB-M87/Kinetra-Lab/issues/789), [Kinetra-Lab#790](https://github.com/SMB-M87/Kinetra-Lab/issues/790) | $11.91 | 161 |
| `session_01PNJvEkipyCMD9CRksCu6NK` | [Kinetra-Lab#501](https://github.com/SMB-M87/Kinetra-Lab/issues/501), [Kinetra-Lab#804](https://github.com/SMB-M87/Kinetra-Lab/issues/804) | $11.12 | 117 |
| `session_01PNJvEku8azrfcVndYkrZHs` | [Kinetra-Lab#805](https://github.com/SMB-M87/Kinetra-Lab/issues/805) | $10.76 | 129 |
| `session_01PNJvEpdTsQXRaZCUSx9Kjq` | [Kinetra-Lab#775](https://github.com/SMB-M87/Kinetra-Lab/issues/775) | $9.92 | 134 |
| `session_01PNJvEp4Ja8XEmTXj6fTruT` | [Kinetra-Lab#803](https://github.com/SMB-M87/Kinetra-Lab/issues/803) | $9.70 | 118 |
| `session_01PNJvEogtyVbCb7w36UTzcT` | [Kinetra-Lab#778](https://github.com/SMB-M87/Kinetra-Lab/issues/778) | $9.29 | 105 |
| `session_01X7aQDF46CT5fPVzJyAQjRW` | [Kinetra#311](https://github.com/SMB-M87/Kinetra/issues/311), [Kinetra#319](https://github.com/SMB-M87/Kinetra/issues/319), [Kinetra-Lab#701](https://github.com/SMB-M87/Kinetra-Lab/issues/701) | $9.21 | 63 |
| `session_01PNJvEkzGQVNgcG7nLcV2tX` | [Kinetra-Lab#795](https://github.com/SMB-M87/Kinetra-Lab/issues/795) | $9.05 | 122 |
| `session_01PNJvEmsX8TTwbgPEhzut2r` | [Kinetra#337](https://github.com/SMB-M87/Kinetra/issues/337), [Kinetra-Lab#787](https://github.com/SMB-M87/Kinetra-Lab/issues/787) | $8.75 | 112 |
| `session_01PNJvEoGPL5tCjon8RUPZ44` | [Kinetra#338](https://github.com/SMB-M87/Kinetra/issues/338) | $8.62 | 135 |
| `session_01PNJvEkeZEjy8Z1cvyyRs4V` | [Kinetra#328](https://github.com/SMB-M87/Kinetra/issues/328), [Kinetra#329](https://github.com/SMB-M87/Kinetra/issues/329) | $8.23 | 108 |
| `session_01PNJvEodiybkjFf5Pm4u4GP` | [Kinetra-Lab#783](https://github.com/SMB-M87/Kinetra-Lab/issues/783) | $7.84 | 85 |
| `session_01PNJvEpGSL4qCnFNUX3SNcG` | [Kinetra#341](https://github.com/SMB-M87/Kinetra/issues/341) | $7.51 | 98 |
| `session_01PNJvEotiNWjYrgbGdfWEER` | [Kinetra-Lab#800](https://github.com/SMB-M87/Kinetra-Lab/issues/800) | $7.51 | 89 |
| `session_01X7aQDC2gnZBbzqAfT5PDkL` | [Kinetra-Lab#744](https://github.com/SMB-M87/Kinetra-Lab/issues/744) | $6.78 | 69 |
| `session_01PNJvEox23zyCwNv98BfLrp` | [Kinetra#346](https://github.com/SMB-M87/Kinetra/issues/346) | $6.50 | 99 |
| `session_01X7aQDCny4ZdYHPQWwR8Uub` | [Kinetra-Lab#745](https://github.com/SMB-M87/Kinetra-Lab/issues/745) | $6.27 | 64 |
| `session_01PNJvEkfVYpbR4HjFCeKNBW` | [Kinetra#324](https://github.com/SMB-M87/Kinetra/issues/324) | $6.01 | 58 |
| `session_01X7aQDFaQ6Kcy8zJdsLuhHf` | [Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/issues/718) | $5.80 | 64 |
| `session_01PNJvEpnSNWxFdLNwEhTNm7` | [Kinetra-Lab#791](https://github.com/SMB-M87/Kinetra-Lab/issues/791) | $5.33 | 64 |
| `session_01PNJvEpQ7gqmLTAf7BNr8fB` | [Kinetra#344](https://github.com/SMB-M87/Kinetra/issues/344) | $5.33 | 84 |
| `session_01PNJvEm5at6hTKX3RwLLSrq` | [Kinetra-Lab#796](https://github.com/SMB-M87/Kinetra-Lab/issues/796) | $4.91 | 54 |
| `session_01PNJvEm87gyGRFza6M5vikM` | [Kinetra-Lab#781](https://github.com/SMB-M87/Kinetra-Lab/issues/781) | $4.41 | 50 |
| `session_01PNJvEp8AzyQXc6AQneDWrD` | [Kinetra#322](https://github.com/SMB-M87/Kinetra/issues/322) | $4.34 | 52 |
| `session_01X7aQDDYQVLKDrz3j4qiFN7` | [Kinetra-Lab#747](https://github.com/SMB-M87/Kinetra-Lab/issues/747) | $4.04 | 55 |
| `session_01X7aQDFSjEiC485M9paxGFN` | [Kinetra#312](https://github.com/SMB-M87/Kinetra/issues/312) | $4.00 | 67 |
| `session_01X7aQDCt3urpdhGqvW7f2sJ` | [Kinetra#317](https://github.com/SMB-M87/Kinetra/issues/317) | $4.00 | 51 |
| `session_01PNJvEo22dZv2QQ3ovtWjaJ` | [Kinetra-Lab#758](https://github.com/SMB-M87/Kinetra-Lab/issues/758) | $3.83 | 43 |
| `session_01PNJvEkKayW38fuw84shc58` | [Kinetra#321](https://github.com/SMB-M87/Kinetra/issues/321) | $3.61 | 43 |
| `session_01X7aQDDuKpce5LCrJDBKL3i` | [Kinetra-Lab#743](https://github.com/SMB-M87/Kinetra-Lab/issues/743) | $3.55 | 34 |
| `session_01X7aQDFg1SyDkmEqM686kaf` | [Kinetra#270](https://github.com/SMB-M87/Kinetra/issues/270), [Kinetra-Lab#707](https://github.com/SMB-M87/Kinetra-Lab/issues/707) | $3.48 | 57 |
| `session_01X7aQDFhTWQ9CHuzdzVqyyZ` | [Kinetra#310](https://github.com/SMB-M87/Kinetra/issues/310) | $3.47 | 61 |
| `session_01X7aQDDAwucKteiXn9C4QMJ` | [Kinetra#293](https://github.com/SMB-M87/Kinetra/issues/293) | $3.39 | 60 |
| `session_01X7aQDDA8nnEH4ZbaAQBcvM` | [Kinetra#315](https://github.com/SMB-M87/Kinetra/issues/315) | $3.39 | 69 |
| `session_01X7aQDEnT7rVijkJzcQ7Z9g` | [Kinetra#313](https://github.com/SMB-M87/Kinetra/issues/313) | $3.32 | 52 |
| `session_01PNJvEmH7BYeDU9Lx3CnZns` | [Kinetra-Lab#774](https://github.com/SMB-M87/Kinetra-Lab/issues/774) | $2.92 | 35 |
| `session_01X7aQDGcJiXuJaBDVeA5gJG` | [Kinetra#275](https://github.com/SMB-M87/Kinetra/issues/275) | $2.66 | 47 |
| `session_01X7aQDDQQmzNzWrACKiE1o8` | [Kinetra#264](https://github.com/SMB-M87/Kinetra/issues/264) | $2.61 | 37 |
| `session_01X7aQDC3RgXE9SQxMFJEaUX` | [Kinetra#314](https://github.com/SMB-M87/Kinetra/issues/314) | $2.60 | 37 |
| `session_01PNJvEm1ZYBfbngrmR2wZho` | [Kinetra#323](https://github.com/SMB-M87/Kinetra/issues/323) | $2.58 | 38 |
| `session_01X7aQDDGxK42BTW4xLLX92D` | [Kinetra#265](https://github.com/SMB-M87/Kinetra/issues/265) | $2.55 | 59 |
| `session_01PNJvEnWwfMr1YNHQEg85Fk` | [Kinetra-Lab#763](https://github.com/SMB-M87/Kinetra-Lab/issues/763), [Kinetra-Lab#765](https://github.com/SMB-M87/Kinetra-Lab/issues/765) | $2.49 | 33 |
| `session_01X7aQDCYAKVMv3Vq9Bgcyqf` | [Kinetra#309](https://github.com/SMB-M87/Kinetra/issues/309) | $2.40 | 41 |
| `session_01PNJvEpocK2qtX52mkSMcA6` | [Kinetra#342](https://github.com/SMB-M87/Kinetra/issues/342), [Kinetra-Lab#793](https://github.com/SMB-M87/Kinetra-Lab/issues/793) | $2.38 | 26 |
| `session_01PNJvEpBHmyCEcZTnGr6PPe` | [Kinetra#331](https://github.com/SMB-M87/Kinetra/issues/331) | $2.33 | 34 |
| `session_01X7aQDGZ3Wvdujm8EEu5T2x` | [Kinetra#304](https://github.com/SMB-M87/Kinetra/issues/304) | $2.19 | 26 |
| `session_01X7aQDFegpPUU11eBwzyVKF` | [Kinetra#299](https://github.com/SMB-M87/Kinetra/issues/299) | $2.11 | 22 |
| `session_01X7aQDEZqamPmGFE3FGoBny` | [Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/issues/731) | $2.05 | 25 |
| `session_01X7aQDFLhbRxjMhyAVUP1Wi` | [Kinetra#288](https://github.com/SMB-M87/Kinetra/issues/288) | $2.03 | 45 |
| `session_01X7aQDEJ15rVYPzo7nZ7jja` | [Kinetra#298](https://github.com/SMB-M87/Kinetra/issues/298) | $1.95 | 32 |
| `session_01X7aQDC4EJcffEesW6fELM8` | [Kinetra#305](https://github.com/SMB-M87/Kinetra/issues/305) | $1.90 | 25 |
| `session_01PNJvEkkG3P5gYGSU8jB2jJ` | [Kinetra#347](https://github.com/SMB-M87/Kinetra/issues/347) | $1.87 | 26 |
| `session_01X7aQDGFLAEUmEhmQkUmcnN` | [Kinetra#316](https://github.com/SMB-M87/Kinetra/issues/316) | $1.71 | 21 |
| `session_01PNJvEkEz9jDdA7ayEY4PqC` | [Kinetra#340](https://github.com/SMB-M87/Kinetra/issues/340) | $1.68 | 19 |
| `session_01PNJvEnW3atFb2aTnLec7Kr` | [Kinetra-Lab#799](https://github.com/SMB-M87/Kinetra-Lab/issues/799) | $1.67 | 17 |
| `session_01X7aQDChPCgMdKWtjEBXwTL` | [Kinetra#274](https://github.com/SMB-M87/Kinetra/issues/274) | $1.60 | 20 |
| `session_01X7aQDEHkxLbqVFDxjcDVE9` | [Kinetra#318](https://github.com/SMB-M87/Kinetra/issues/318) | $1.54 | 17 |
| `session_01PNJvEnUfjLPFLk6p13f7JE` | [Kinetra#332](https://github.com/SMB-M87/Kinetra/issues/332) | $1.52 | 15 |
| `session_01X7aQDFmGx9cQyVdCno9qZa` | [Kinetra-Lab#734](https://github.com/SMB-M87/Kinetra-Lab/issues/734) | $1.40 | 21 |
| `session_01X7aQDCQsnR9w1VD2zGbCe8` | [Kinetra-Lab#730](https://github.com/SMB-M87/Kinetra-Lab/issues/730) | $1.37 | 23 |
| `session_01X7aQDGSgnaDwfUJuSaYgtW` | [Kinetra-Lab#719](https://github.com/SMB-M87/Kinetra-Lab/issues/719) | $1.26 | 15 |
| `session_01X7aQDFa9E91GudWYN5DEor` | [Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/issues/693) | $1.24 | 15 |
| `session_01X7aQDE4YDpBRvUrWVR5eHe` | [Kinetra#279](https://github.com/SMB-M87/Kinetra/issues/279) | $1.01 | 14 |
| `session_01X7aQDGQVpaF4M8DHzr4YXo` | [Kinetra#271](https://github.com/SMB-M87/Kinetra/issues/271) | $1.00 | 16 |
| `session_01PNJvEocChXxTyTE6LtPNUk` | [Kinetra-Lab#776](https://github.com/SMB-M87/Kinetra-Lab/issues/776) | $0.85 | 11 |
| `session_01X7aQDGBgdkwD3rpbq1Kumj` | [Kinetra-Lab#717](https://github.com/SMB-M87/Kinetra-Lab/issues/717) | $0.82 | 10 |
| `session_01X7aQDGaycK8UuQDesdMb3v` | [Kinetra#295](https://github.com/SMB-M87/Kinetra/issues/295) | $0.82 | 10 |
| `session_01X7aQDELZNrnxs8fFmDmqP2` | [Kinetra#308](https://github.com/SMB-M87/Kinetra/issues/308) | $0.75 | 7 |
| `session_01X7aQDGKSiV1x3Nmft6vb5m` | [Kinetra#291](https://github.com/SMB-M87/Kinetra/issues/291) | $0.73 | 10 |
| `session_01X7aQDCZFJmNkdZPLX6snAY` | [Kinetra#286](https://github.com/SMB-M87/Kinetra/issues/286) | $0.67 | 10 |
| `session_01X7aQDFmVbLARDEfWvFzx1D` | [Kinetra#283](https://github.com/SMB-M87/Kinetra/issues/283) | $0.63 | 6 |
| `session_01X7aQDFpRx5qc8yGrdzogxa` | [Kinetra#277](https://github.com/SMB-M87/Kinetra/issues/277) | $0.63 | 7 |
| `session_01X7aQDG5tPPJvtocnvqEgpk` | [Kinetra-Lab#742](https://github.com/SMB-M87/Kinetra-Lab/issues/742) | $0.62 | 6 |
| `session_01X7aQDG2cRp7ejVCD4zCSXK` | [Kinetra#303](https://github.com/SMB-M87/Kinetra/issues/303) | $0.62 | 6 |
| `session_01PNJvEotN3TEaaq4dRy1Jez` | [Kinetra#327](https://github.com/SMB-M87/Kinetra/issues/327) | $0.61 | 6 |
| `session_01X7aQDCuUUWFrb6qVNTh4zt` | [Kinetra#269](https://github.com/SMB-M87/Kinetra/issues/269) | $0.61 | 7 |
| `session_01X7aQDEUyeBUY8AEFW97R7b` | [Kinetra-Lab#725](https://github.com/SMB-M87/Kinetra-Lab/issues/725) | $0.58 | 6 |
| `session_01X7aQDEUJCteg3GT2reoqAG` | [Kinetra#281](https://github.com/SMB-M87/Kinetra/issues/281) | $0.53 | 7 |
| `session_01PNJvEkcuXL2gTp5ctH3nEB` | [Kinetra#326](https://github.com/SMB-M87/Kinetra/issues/326) | $0.45 | 4 |

## Per pull request or issue

| Where | Sprint | Spent | Pages written |
|---|---|---|---|
| [Kinetra#262](https://github.com/SMB-M87/Kinetra/issues/262) | no milestone | $58.86 | 688 |
| [Kinetra-Lab#699](https://github.com/SMB-M87/Kinetra-Lab/issues/699) | v0.3.0 | $16.63 | 227 |
| [Kinetra-Lab#779](https://github.com/SMB-M87/Kinetra-Lab/issues/779) | no milestone | $15.68 | 180 |
| [Kinetra#285](https://github.com/SMB-M87/Kinetra/issues/285) | no milestone | $14.87 | 224 |
| [Kinetra-Lab#748](https://github.com/SMB-M87/Kinetra-Lab/issues/748) | no milestone | $14.36 | 175 |
| [Kinetra-Lab#782](https://github.com/SMB-M87/Kinetra-Lab/issues/782) | no milestone | $14.09 | 184 |
| [Kinetra-Lab#797](https://github.com/SMB-M87/Kinetra-Lab/issues/797) | no milestone | $12.96 | 174 |
| [Kinetra-Lab#771](https://github.com/SMB-M87/Kinetra-Lab/issues/771) | no milestone | $12.57 | 176 |
| [Kinetra-Lab#805](https://github.com/SMB-M87/Kinetra-Lab/issues/805) | no milestone | $10.76 | 129 |
| [Kinetra-Lab#775](https://github.com/SMB-M87/Kinetra-Lab/issues/775) | v0.3.0 | $9.92 | 134 |
| [Kinetra-Lab#803](https://github.com/SMB-M87/Kinetra-Lab/issues/803) | v0.3.0 | $9.70 | 118 |
| [Kinetra-Lab#788](https://github.com/SMB-M87/Kinetra-Lab/issues/788) | no milestone | $9.49 | 139 |
| [Kinetra-Lab#778](https://github.com/SMB-M87/Kinetra-Lab/issues/778) | v0.3.0 | $9.29 | 105 |
| [Kinetra-Lab#795](https://github.com/SMB-M87/Kinetra-Lab/issues/795) | no milestone | $9.05 | 122 |
| [Kinetra#338](https://github.com/SMB-M87/Kinetra/issues/338) | no milestone | $8.62 | 135 |
| [Kinetra-Lab#783](https://github.com/SMB-M87/Kinetra-Lab/issues/783) | v0.3.0 | $7.84 | 85 |
| [Kinetra#341](https://github.com/SMB-M87/Kinetra/issues/341) | no milestone | $7.51 | 98 |
| [Kinetra-Lab#800](https://github.com/SMB-M87/Kinetra-Lab/issues/800) | no milestone | $7.51 | 89 |
| [Kinetra-Lab#787](https://github.com/SMB-M87/Kinetra-Lab/issues/787) | v0.3.0 | $7.22 | 69 |
| [Kinetra-Lab#744](https://github.com/SMB-M87/Kinetra-Lab/issues/744) | v0.3.0 | $6.78 | 69 |
| [Kinetra#329](https://github.com/SMB-M87/Kinetra/issues/329) | no milestone | $6.74 | 100 |
| [Kinetra#319](https://github.com/SMB-M87/Kinetra/issues/319) | no milestone | $6.54 | 41 |
| [Kinetra#346](https://github.com/SMB-M87/Kinetra/issues/346) | v0.3.0 | $6.50 | 99 |
| [Kinetra-Lab#804](https://github.com/SMB-M87/Kinetra-Lab/issues/804) | no milestone | $6.38 | 59 |
| [Kinetra-Lab#745](https://github.com/SMB-M87/Kinetra-Lab/issues/745) | no milestone | $6.27 | 64 |
| [Kinetra#324](https://github.com/SMB-M87/Kinetra/issues/324) | no milestone | $6.01 | 58 |
| [Kinetra-Lab#718](https://github.com/SMB-M87/Kinetra-Lab/issues/718) | v0.3.0 | $5.80 | 64 |
| [Kinetra-Lab#791](https://github.com/SMB-M87/Kinetra-Lab/issues/791) | v0.3.0 | $5.33 | 64 |
| [Kinetra#344](https://github.com/SMB-M87/Kinetra/issues/344) | no milestone | $5.33 | 84 |
| [Kinetra-Lab#796](https://github.com/SMB-M87/Kinetra-Lab/issues/796) | no milestone | $4.91 | 54 |
| [Kinetra-Lab#501](https://github.com/SMB-M87/Kinetra-Lab/issues/501) | v0.3.0 | $4.74 | 58 |
| [Kinetra-Lab#781](https://github.com/SMB-M87/Kinetra-Lab/issues/781) | v0.3.0 | $4.41 | 50 |
| [Kinetra#322](https://github.com/SMB-M87/Kinetra/issues/322) | no milestone | $4.34 | 52 |
| [Kinetra-Lab#747](https://github.com/SMB-M87/Kinetra-Lab/issues/747) | no milestone | $4.04 | 55 |
| [Kinetra#312](https://github.com/SMB-M87/Kinetra/issues/312) | no milestone | $4.00 | 67 |
| [Kinetra#317](https://github.com/SMB-M87/Kinetra/issues/317) | no milestone | $4.00 | 51 |
| [Kinetra#264](https://github.com/SMB-M87/Kinetra/issues/264) | no milestone | $3.89 | 43 |
| [Kinetra-Lab#758](https://github.com/SMB-M87/Kinetra-Lab/issues/758) | v0.3.0 | $3.83 | 43 |
| [Kinetra#321](https://github.com/SMB-M87/Kinetra/issues/321) | no milestone | $3.61 | 43 |
| [Kinetra-Lab#743](https://github.com/SMB-M87/Kinetra-Lab/issues/743) | v0.3.0 | $3.55 | 34 |
| [Kinetra#270](https://github.com/SMB-M87/Kinetra/issues/270) | v0.3.0 | $3.48 | 57 |
| [Kinetra#310](https://github.com/SMB-M87/Kinetra/issues/310) | no milestone | $3.47 | 61 |
| [Kinetra#293](https://github.com/SMB-M87/Kinetra/issues/293) | no milestone | $3.39 | 60 |
| [Kinetra#315](https://github.com/SMB-M87/Kinetra/issues/315) | no milestone | $3.39 | 69 |
| [Kinetra#313](https://github.com/SMB-M87/Kinetra/issues/313) | no milestone | $3.32 | 52 |
| [Kinetra-Lab#774](https://github.com/SMB-M87/Kinetra-Lab/issues/774) | v0.3.0 | $2.92 | 35 |
| [Kinetra#275](https://github.com/SMB-M87/Kinetra/issues/275) | v0.3.0 | $2.66 | 47 |
| [Kinetra#314](https://github.com/SMB-M87/Kinetra/issues/314) | no milestone | $2.60 | 37 |
| [Kinetra#323](https://github.com/SMB-M87/Kinetra/issues/323) | no milestone | $2.58 | 38 |
| [Kinetra#265](https://github.com/SMB-M87/Kinetra/issues/265) | no milestone | $2.55 | 59 |
| [Kinetra-Lab#789](https://github.com/SMB-M87/Kinetra-Lab/issues/789) | v0.3.0 | $2.42 | 22 |
| [Kinetra#309](https://github.com/SMB-M87/Kinetra/issues/309) | no milestone | $2.40 | 41 |
| [Kinetra#331](https://github.com/SMB-M87/Kinetra/issues/331) | no milestone | $2.33 | 34 |
| [Kinetra#304](https://github.com/SMB-M87/Kinetra/issues/304) | v0.3.0 | $2.19 | 26 |
| [Kinetra#299](https://github.com/SMB-M87/Kinetra/issues/299) | no milestone | $2.11 | 22 |
| [Kinetra-Lab#731](https://github.com/SMB-M87/Kinetra-Lab/issues/731) | v0.3.0 | $2.05 | 25 |
| [Kinetra#288](https://github.com/SMB-M87/Kinetra/issues/288) | v0.3.0 | $2.03 | 45 |
| [Kinetra#298](https://github.com/SMB-M87/Kinetra/issues/298) | no milestone | $1.95 | 32 |
| [Kinetra#305](https://github.com/SMB-M87/Kinetra/issues/305) | v0.3.0 | $1.90 | 25 |
| [Kinetra#311](https://github.com/SMB-M87/Kinetra/issues/311) | no milestone | $1.87 | 17 |
| [Kinetra#347](https://github.com/SMB-M87/Kinetra/issues/347) | v0.3.0 | $1.87 | 26 |
| [Kinetra#316](https://github.com/SMB-M87/Kinetra/issues/316) | v0.3.0 | $1.71 | 21 |
| [Kinetra#340](https://github.com/SMB-M87/Kinetra/issues/340) | v0.3.0 | $1.68 | 19 |
| [Kinetra-Lab#799](https://github.com/SMB-M87/Kinetra-Lab/issues/799) | no milestone | $1.67 | 17 |
| [Kinetra-Lab#793](https://github.com/SMB-M87/Kinetra-Lab/issues/793) | v0.3.0 | $1.65 | 15 |
| [Kinetra#274](https://github.com/SMB-M87/Kinetra/issues/274) | v0.3.0 | $1.60 | 20 |
| [Kinetra#318](https://github.com/SMB-M87/Kinetra/issues/318) | v0.3.0 | $1.54 | 17 |
| [Kinetra#337](https://github.com/SMB-M87/Kinetra/issues/337) | v0.3.0 | $1.53 | 43 |
| [Kinetra#332](https://github.com/SMB-M87/Kinetra/issues/332) | v0.3.0 | $1.52 | 15 |
| [Kinetra-Lab#763](https://github.com/SMB-M87/Kinetra-Lab/issues/763) | v0.3.0 | $1.51 | 23 |
| [Kinetra#328](https://github.com/SMB-M87/Kinetra/issues/328) | no milestone | $1.49 | 8 |
| [Kinetra-Lab#734](https://github.com/SMB-M87/Kinetra-Lab/issues/734) | v0.3.0 | $1.40 | 21 |
| [Kinetra-Lab#730](https://github.com/SMB-M87/Kinetra-Lab/issues/730) | v0.3.0 | $1.37 | 23 |
| [Kinetra-Lab#719](https://github.com/SMB-M87/Kinetra-Lab/issues/719) | v0.3.0 | $1.26 | 15 |
| [Kinetra-Lab#693](https://github.com/SMB-M87/Kinetra-Lab/issues/693) | v0.3.0 | $1.24 | 15 |
| [Kinetra#279](https://github.com/SMB-M87/Kinetra/issues/279) | v0.3.0 | $1.01 | 14 |
| [Kinetra#271](https://github.com/SMB-M87/Kinetra/issues/271) | v0.3.0 | $1.00 | 16 |
| [Kinetra-Lab#765](https://github.com/SMB-M87/Kinetra-Lab/issues/765) | no milestone | $0.98 | 10 |
| [Kinetra-Lab#776](https://github.com/SMB-M87/Kinetra-Lab/issues/776) | v0.3.0 | $0.85 | 11 |
| [Kinetra-Lab#717](https://github.com/SMB-M87/Kinetra-Lab/issues/717) | v0.3.0 | $0.82 | 10 |
| [Kinetra#295](https://github.com/SMB-M87/Kinetra/issues/295) | no milestone | $0.82 | 10 |
| [Kinetra-Lab#701](https://github.com/SMB-M87/Kinetra-Lab/issues/701) | v0.3.0 | $0.79 | 6 |
| [Kinetra#308](https://github.com/SMB-M87/Kinetra/issues/308) | v0.3.0 | $0.75 | 7 |
| [Kinetra#291](https://github.com/SMB-M87/Kinetra/issues/291) | no milestone | $0.73 | 10 |
| [Kinetra#342](https://github.com/SMB-M87/Kinetra/issues/342) | no milestone | $0.73 | 11 |
| [Kinetra#286](https://github.com/SMB-M87/Kinetra/issues/286) | v0.3.0 | $0.67 | 10 |
| [Kinetra#283](https://github.com/SMB-M87/Kinetra/issues/283) | v0.3.0 | $0.63 | 6 |
| [Kinetra#277](https://github.com/SMB-M87/Kinetra/issues/277) | v0.3.0 | $0.63 | 7 |
| [Kinetra-Lab#742](https://github.com/SMB-M87/Kinetra-Lab/issues/742) | v0.3.0 | $0.62 | 6 |
| [Kinetra#303](https://github.com/SMB-M87/Kinetra/issues/303) | v0.3.0 | $0.62 | 6 |
| [Kinetra#327](https://github.com/SMB-M87/Kinetra/issues/327) | no milestone | $0.61 | 6 |
| [Kinetra#269](https://github.com/SMB-M87/Kinetra/issues/269) | v0.3.0 | $0.61 | 7 |
| [Kinetra-Lab#725](https://github.com/SMB-M87/Kinetra-Lab/issues/725) | v0.3.0 | $0.58 | 6 |
| [Kinetra#281](https://github.com/SMB-M87/Kinetra/issues/281) | v0.3.0 | $0.53 | 7 |
| [Kinetra#326](https://github.com/SMB-M87/Kinetra/issues/326) | v0.3.0 | $0.45 | 4 |
| [Kinetra-Lab#713](https://github.com/SMB-M87/Kinetra-Lab/issues/713) | v0.3.0 | $0.18 | 1 |
| [Kinetra#266](https://github.com/SMB-M87/Kinetra/issues/266) | v0.3.0 | $0.00 | 0 |
| [Kinetra-Lab#707](https://github.com/SMB-M87/Kinetra-Lab/issues/707) | no milestone | $0.00 | 0 |
| [Kinetra-Lab#714](https://github.com/SMB-M87/Kinetra-Lab/issues/714) | v0.3.0 | $0.00 | 0 |
| [Kinetra-Lab#715](https://github.com/SMB-M87/Kinetra-Lab/issues/715) | v0.3.0 | $0.00 | 0 |
| [Kinetra#276](https://github.com/SMB-M87/Kinetra/issues/276) | v0.3.0 | $0.00 | 0 |
| [Kinetra#278](https://github.com/SMB-M87/Kinetra/issues/278) | v0.3.0 | $0.00 | 0 |
| [Kinetra-Lab#790](https://github.com/SMB-M87/Kinetra-Lab/issues/790) | v0.3.0 | $0.00 | 0 |
