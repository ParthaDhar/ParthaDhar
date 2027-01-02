# Partha Dhar

Technical Solution Architect, backend and platform engineer. Kolkata, India.\
I build things that run unattended, and I write down where they break.

## Selected work

| Project | What it is | Notable |
|---|---|---|
| [listenbrainz-widget](https://github.com/ParthaDhar/listenbrainz-widget) | Self-hosted now-playing SVG cards for ListenBrainz, MIT. [Live](https://lb.parthadhar.com/widget/PaulDr/c108c6b11cd6eda37aed766da58e6f33b7c0b0f9a1ba8da88158c848a54ea5e4?theme=dark&layout=default&palette=classic&count=1) | Display-privacy flags are bound to the token at issue time, so editing the URL cannot widen them. ETag plus a soft-refresh parameter to beat a proxy that cached the fallback art. |
| Vehicle telemetry server (not public) | Laravel rewrite of an existing PHP server, live in Docker on my own VPS since September 2026 | Loaded with 892 earlier recorded sessions of my motorcycle, 92.7 million readings. 782 automated tests on SQLite and MariaDB. A deployment goes back when the health check fails. |
| [iswap-contracts](https://github.com/ParthaDhar/iswap-contracts) | Uniswap-V2-style AMM contracts ported to TRON, deployed snapshot | A distinct CREATE2 init-code hash per network, and both Base58 and hex forms of every deployed address. Get the hash wrong and every pair address silently resolves to nothing. |
| PDF text recovery (2025) | Decoder for government PDFs whose fonts turn all copied text into shifted characters | A character-identifier (CID) mapping decodes the embedded fonts. 7,936 PDFs downloaded and checked, the 938 of five areas decoded, cross-check API calls self-throttled to 2 req/s under a published 50 req/s limit. |

## Also shipped, not here

Client and company work, so no names:

- About 25 client projects as their solution architect since December 2024: feasibility, estimates,
  design, reviews. At least eight went from my estimate or design into development.
- Cryptocurrency exchange infrastructure handling real money, with BTC, ETH and TRON full
  nodes in production.
- A legacy AWS and ColdFusion estate whose database holds records back to 1994, which I
  helped modernise step by step.
- A serverless invoice pipeline on AWS Lambda, as its sole engineer: in production, fed by two
  providers, more than 43,000 invoices by the end of 2026, a database snapshot before each of the
  last 17 migrations.
- Code-quality scans with a self-hosted SonarQube and GitLab CI, wired into three
  repositories in late 2024, with a script that files the findings back as de-duplicated issues.

Public, under an organisation account rather than mine:

- Three interfaces of a multi-chain AMM, as second committer, from the organisation's first
  week. Live since 2022.

## How I work

- Measure before deciding, and keep the measurement next to the decision.
- End with the limits: what I did not check, and which of my own earlier conclusions were wrong.
- Guardrail before feature. Dry run by default. Make the dangerous operation structurally
  unable to do the wrong thing, rather than adding a confirmation.
- Smallest thing that works. A new dependency is a conversation, not an edit.
- Most of my code is now written with an AI coding assistant: I decide what is built and approve
  larger designs first.

## Stack

Python - PHP / Laravel - Node - TypeScript - Bash - Solidity\
AWS - Docker - GitLab CI - GitHub Actions - nginx - Apache - systemd\
Postgres - MySQL - SQLite - DuckDB - Redis - MongoDB - Solr\
SonarQube - opengrep - grype - trivy - iptables / ipset

## Elsewhere

[parthadhar.com](https://parthadhar.com) - [cv.parthadhar.com](https://cv.parthadhar.com) - [LinkedIn](https://www.linkedin.com/in/parthadhar/) - [parthadhar@hotmail.com](mailto:parthadhar@hotmail.com)
