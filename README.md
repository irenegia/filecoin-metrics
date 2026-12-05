# Filecoin Metrics

A collection of Filecoin metrics dashboards. All dashboards are self-contained HTML files viewable in any browser.

## Dashboards

### [Filecoin Economy Flows](https://irenegia.github.io/filecoin-metrics/EconomyFlows/)

**Live dashboard:** <https://irenegia.github.io/filecoin-metrics/EconomyFlows/>

An ultrasound.money-inspired live view of the FIL token economy, redesigned with a Filecoin-native dark dashboard UX:

- **Hero board** — circulating FIL, daily supply change, total burn/issuance, and annualized flow gauges
- **Supply** — circulating FIL since mainnet launch, plus the live accounting line (mined + vested − locked − burned = circulating)
- **Issuance and burn** — FIL minted and destroyed per day
- **Issuance offset** — burn as a share of issuance (1.0x = supply-neutral), trailing 365d/30d and monthly
- **Burn leaderboard** — burn ranked by protocol mechanism (7d/30d/all time), plus the one app with its own attribution (Filecoin Onchain Cloud)

Data is sourced from the [Filecoin Data Portal](https://filecoindataportal.xyz) `daily_network_metrics.parquet` dataset. A GitHub Actions workflow runs `EconomyFlows/build_seed.py` daily at 07:00 UTC and commits the refreshed `EconomyFlows/seed.json`; the page reads only that file plus a live CoinGecko price. One exception: the burn-by-mechanism split comes from the [Starboard Network Health API](https://networkhealth.starboard.ventures), because the portal's daily metrics do not itemize burn by mechanism reliably. The FOC row comes from the FOC contract index (FilecoinPay + PDPVerifier events), dated on the page. To trigger manually: Actions > Update Economy Flows Data > Run workflow. To run locally: `pip install duckdb && python EconomyFlows/build_seed.py`

### [L1 Health Metrics](https://irenegia.github.io/filecoin-metrics/filecoin_l1_health_dashboard.html)

**Live dashboard:** <https://irenegia.github.io/filecoin-metrics/filecoin_l1_health_dashboard.html>

Companion charts for the L1 Health Metrics Framework report.

- **Decentralization** — reward concentration (top 1/5/10 owner share), count of owners with rewards in the last 30 days, Nakamoto Coefficient @33%
- **Consensus Security** — estimated 33% attack cost (FIL), total value locked, attack ROI

Data sourced from [Filecoin Data Portal](https://filecoindataportal.xyz) parquet datasets. Each miner's current owner comes from Filecoin RPC and is saved in `miner_owners.csv`; history uses that current owner. The attack cost uses the initial pledge per 32 GiB QAP saved in `pledge_per_qap.csv`: up to 2026-02-26 from the "Cost of 33% attack (pledge)" spreadsheet, after that from new sectors read daily on Filecoin RPC. A GitHub Actions workflow runs `update_dashboard.py` daily at 06:00 UTC to keep charts current. To trigger manually: Actions > Update L1 Health Dashboard > Run workflow.

To run locally: `pip install duckdb && python update_dashboard.py`
