# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T05:07:26.318025+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9460`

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

- `news_risk_high->crypto_major_24h` score `82.1281` n `49` status `ready` deltaP `47.0026` edge `6.6423` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.6659` n `49` status `ready` deltaP `42.7083` edge `5.6041` maxDD `0.0`
- `news_risk_high->unknown_24h` score `34.8551` n `49` status `ready` deltaP `3.2986` edge `2.8826` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0901` n `31` status `ready` deltaP `51.9817` edge `1.4943` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.9864` n `49` status `ready` deltaP `44.7457` edge `1.3011` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9248` n `49` status `ready` deltaP `31.5735` edge `1.0034` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4881` n `49` status `ready` deltaP `29.1345` edge `0.7594` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9208` n `31` status `ready` deltaP `30.1879` edge `0.6762` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2894` n `49` status `ready` deltaP `41.3513` edge `0.3807` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.9938` n `49` status `ready` deltaP `50.8645` edge `0.1746` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7767` n `49` status `ready` deltaP `50.3898` edge `0.1497` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.0024` n `31` status `ready` deltaP `17.061` edge `0.3318` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3516` n `49` status `ready` deltaP `45.9277` edge `0.0754` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.4514` n `49` status `ready` deltaP `9.6878` edge `0.2681` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4273` n `49` status `ready` deltaP `30.8363` edge `0.0148` maxDD `-0.1146`
- `market_context_high->equity_4h` score `1.8419` n `31` status `ready` deltaP `16.3454` edge `0.0969` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7461` n `31` status `ready` deltaP `22.5414` edge `0.0264` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7057` n `31` status `ready` deltaP `20.6382` edge `0.0228` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5781` n `49` status `ready` deltaP `22.7663` edge `0.0147` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.4309` n `49` status `ready` deltaP `6.2049` edge `0.1742` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
