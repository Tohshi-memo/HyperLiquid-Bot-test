# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T06:07:29.397309+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10717`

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

- `news_risk_high->unknown_4h` score `725.3952` n `39` status `ready` deltaP `-0.2228` edge `60.4583` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `711.4576` n `46` status `ready` deltaP `3.125` edge `59.2673` maxDD `0.0`
- `market_context_high->unknown_4h` score `360.8616` n `48` status `ready` deltaP `7.4695` edge `30.022` maxDD `0.0`
- `market_context_high->unknown_1h` score `93.5162` n `48` status `ready` deltaP `2.3204` edge `7.7846` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.2003` n `46` status `ready` deltaP `28.1854` edge `1.0471` maxDD `-1.7979`
- `market_context_high->crypto_major_24h` score `12.4159` n `46` status `ready` deltaP `22.4487` edge `0.9388` maxDD `-2.9704`
- `market_context_high->equity_24h` score `11.9513` n `46` status `ready` deltaP `25.5964` edge `0.8796` maxDD `-3.3443`
- `market_context_high->metal_24h` score `3.4283` n `46` status `ready` deltaP `25.9963` edge `0.1594` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.2592` n `46` status `ready` deltaP `28.1099` edge `0.0989` maxDD `-0.1757`
- `market_context_high->fx_4h` score `2.3696` n `48` status `ready` deltaP `29.065` edge `0.025` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1068` n `48` status `ready` deltaP `19.0549` edge `0.0708` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.7482` n `39` status `ready` deltaP `22.0998` edge `0.0325` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2278` n `48` status `ready` deltaP `13.261` edge `0.0565` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0691` n `39` status `ready` deltaP `17.3859` edge `0.0543` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0471` n `46` status `ready` deltaP `16.2666` edge `0.016` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `0.8746` n `48` status `ready` deltaP `6.1992` edge `0.118` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.826` n `39` status `ready` deltaP `14.9625` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8027` n `48` status `ready` deltaP `1.7277` edge `0.3569` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6197` n `48` status `ready` deltaP `14.5833` edge `0.004` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4713` n `48` status `ready` deltaP `4.4536` edge `0.0986` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
