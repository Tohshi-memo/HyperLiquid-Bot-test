# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T18:22:25.343938+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3887`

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

- `market_context_high->unknown_4h` score `890.4215` n `54` status `ready` deltaP `1.9591` edge `74.1954` maxDD `-0.2004`
- `market_context_high->unknown_1h` score `202.5237` n `54` status `ready` deltaP `3.6316` edge `16.8614` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.7334` n `54` status `ready` deltaP `65.9722` edge `4.8713` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.3772` n `54` status `ready` deltaP `63.7153` edge `4.19` maxDD `0.0`
- `market_context_high->equity_24h` score `26.2566` n `54` status `ready` deltaP `35.2431` edge `1.9531` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.1903` n `54` status `ready` deltaP `50.6267` edge `1.737` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.2829` n `54` status `ready` deltaP `46.2285` edge `1.3577` maxDD `-3.385`
- `market_context_high->commodity_24h` score `9.1471` n `54` status `ready` deltaP `41.1459` edge `0.5803` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.5931` n `54` status `ready` deltaP `34.3383` edge `0.4317` maxDD `-1.229`
- `market_context_high->index_24h` score `5.6187` n `54` status `ready` deltaP `35.7639` edge `0.2298` maxDD `0.0`
- `market_context_high->index_4h` score `1.906` n `54` status `ready` deltaP `19.5461` edge `0.0562` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.6208` n `54` status `ready` deltaP `7.9896` edge `0.2789` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.3139` n `54` status `ready` deltaP `6.6423` edge `0.2239` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `0.8433` n `54` status `ready` deltaP `9.6037` edge `0.0825` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2432` n `54` status `ready` deltaP `8.7935` edge `0.0009` maxDD `-0.2674`
- `market_context_high->commodity_1h` score `-0.35` n `54` status `ready` deltaP `2.0958` edge `-0.0027` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.368` n `54` status `ready` deltaP `1.5137` edge `0.0043` maxDD `-0.2714`
- `market_context_high->fx_4h` score `-0.3854` n `54` status `ready` deltaP `7.1873` edge `-0.0096` maxDD `-1.3012`
- `market_context_high->fx_24h` score `-0.7534` n `54` status `ready` deltaP `10.1273` edge `0.0156` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7908` n `54` status `ready` deltaP `0.0167` edge `0.0179` maxDD `-3.0464`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
