# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T10:07:34.505851+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11534`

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

- `news_risk_high->unknown_24h` score `991.0517` n `66` status `ready` deltaP `6.7708` edge `82.5425` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.0477` n `113` status `ready` deltaP `3.9256` edge `4.6534` maxDD `-0.3812`
- `market_context_high->equity_24h` score `7.6197` n `56` status `ready` deltaP `32.8125` edge `0.658` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2806` n `74` status `ready` deltaP `-4.1066` edge `0.4117` maxDD `-1.2083`
- `market_context_high->crypto_alt_24h` score `4.2269` n `56` status `ready` deltaP `22.7431` edge `0.7876` maxDD `-27.4515`
- `market_context_high->crypto_major_24h` score `3.4834` n `56` status `ready` deltaP `12.8224` edge `0.6469` maxDD `-18.53`
- `market_context_high->index_24h` score `2.9647` n `56` status `ready` deltaP `35.5158` edge `0.0508` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.3777` n `113` status `ready` deltaP `23.0318` edge `0.1529` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.6835` n `66` status `ready` deltaP `29.5928` edge `-0.0159` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.0544` n `56` status `ready` deltaP `14.6578` edge `0.1333` maxDD `-3.3341`
- `news_risk_high->fx_4h` score `0.7513` n `74` status `ready` deltaP `17.4357` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `market_context_high->crypto_alt_4h` score `0.5664` n `113` status `ready` deltaP `8.8941` edge `0.1159` maxDD `-6.2396`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.461` n `113` status `ready` deltaP `12.1667` edge `0.0198` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.4244` n `113` status `ready` deltaP `9.9652` edge `0.0156` maxDD `-0.7333`
- `market_context_high->index_1h` score `0.1545` n `125` status `ready` deltaP `12.4` edge `0.0018` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->fx_24h` score `0.0787` n `56` status `ready` deltaP `11.8056` edge `0.0072` maxDD `-1.3983`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
