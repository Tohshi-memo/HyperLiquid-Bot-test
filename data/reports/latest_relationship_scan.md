# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T15:52:26.257130+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3952`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_4h` score `744.8441` n `58` status `ready` deltaP `2.0869` edge `62.0631` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `60.5981` n `58` status `ready` deltaP `64.2361` edge `4.6216` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `51.9731` n `58` status `ready` deltaP `61.9792` edge `3.9179` maxDD `0.0`
- `market_context_high->equity_24h` score `24.9226` n `58` status `ready` deltaP `33.5069` edge `1.8535` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.3668` n `58` status `ready` deltaP `50.2786` edge `1.6707` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.4654` n `58` status `ready` deltaP `44.0286` edge `1.3063` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.7552` n `58` status `ready` deltaP `40.9422` edge `0.549` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.3952` n `58` status `ready` deltaP `34.5195` edge `0.414` maxDD `-1.229`
- `market_context_high->index_24h` score `5.3598` n `58` status `ready` deltaP `34.0278` edge `0.2198` maxDD `0.0`
- `market_context_high->index_4h` score `1.9632` n `58` status `ready` deltaP `20.6213` edge `0.0538` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.852` n `58` status `ready` deltaP `9.7357` edge `0.2969` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5498` n `58` status `ready` deltaP `8.3884` edge `0.2425` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1626` n `58` status `ready` deltaP `12.2898` edge `0.0912` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3305` n `58` status `ready` deltaP `10.4119` edge `0.0013` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0773` n `58` status `ready` deltaP `5.0279` edge `0.0051` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1941` n `58` status `ready` deltaP `4.269` edge `0.0028` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.4058` n `58` status `ready` deltaP `6.7073` edge `-0.008` maxDD `-1.3089`
- `market_context_high->equity_1h` score `-0.4268` n `58` status `ready` deltaP `3.0818` edge `0.0278` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6226` n `58` status `ready` deltaP `11.9672` edge `0.0201` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7191` n `58` status `ready` deltaP `-15.0704` edge `-0.0434` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
