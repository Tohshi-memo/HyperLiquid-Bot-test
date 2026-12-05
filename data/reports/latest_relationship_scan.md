# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T10:52:32.478994+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3941`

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

- `market_context_high->unknown_4h` score `532.5053` n `71` status `ready` deltaP `2.4025` edge `44.3661` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `46.7369` n `71` status `ready` deltaP `49.6503` edge `3.693` maxDD `-7.341`
- `market_context_high->crypto_alt_24h` score `33.0716` n `71` status `ready` deltaP `43.322` edge `2.8142` maxDD `-23.4301`
- `market_context_high->equity_24h` score `19.6156` n `71` status `ready` deltaP `30.0347` edge `1.4344` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.1243` n `71` status `ready` deltaP `44.2266` edge `1.3575` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `10.5322` n `71` status `ready` deltaP `27.9286` edge `0.9296` maxDD `-14.0485`
- `market_context_high->commodity_24h` score `7.7293` n `71` status `ready` deltaP `41.2583` edge `0.4614` maxDD `-3.3879`
- `market_context_high->index_24h` score `4.5924` n `71` status `ready` deltaP `30.5556` edge `0.179` maxDD `0.0`
- `market_context_high->equity_4h` score `4.4026` n `71` status `ready` deltaP `20.6415` edge `0.2877` maxDD `-1.3409`
- `market_context_high->crypto_major_1h` score `1.4549` n `71` status `ready` deltaP `10.1691` edge `0.2431` maxDD `-7.2824`
- `market_context_high->index_4h` score `0.7103` n `71` status `ready` deltaP `9.4104` edge `0.0408` maxDD `-0.214`
- `market_context_high->fx_1h` score `0.621` n `71` status `ready` deltaP `11.7884` edge `0.0015` maxDD `-0.2674`
- `market_context_high->crypto_alt_1h` score `0.6047` n `71` status `ready` deltaP `3.1268` edge `0.1786` maxDD `-7.0867`
- `market_context_high->commodity_4h` score `0.2452` n `71` status `ready` deltaP `3.9119` edge `0.0706` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.087` n `71` status `ready` deltaP `12.777` edge `-0.0035` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `0.0085` n `71` status `ready` deltaP `8.1344` edge `0.003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.1315` n `71` status `ready` deltaP `3.7046` edge `0.0035` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.6199` n `71` status `ready` deltaP `-0.759` edge `0.0095` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.8426` n `71` status `ready` deltaP `12.028` edge `0.0293` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-2.0557` n `71` status `ready` deltaP `-21.2277` edge `-0.0455` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
