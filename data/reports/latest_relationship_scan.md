# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T05:07:28.555497+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4389`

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

- `market_context_high->unknown_4h` score `967.3643` n `51` status `ready` deltaP `3.6585` edge `80.5893` maxDD `0.0`
- `market_context_high->unknown_1h` score `230.5202` n `51` status `ready` deltaP `3.7131` edge `19.1939` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.5355` n `51` status `ready` deltaP `70.1389` edge `5.2437` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.7508` n `51` status `ready` deltaP `65.625` edge `4.4584` maxDD `0.0`
- `market_context_high->equity_24h` score `28.5797` n `51` status `ready` deltaP `38.5417` edge `2.1247` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.8425` n `51` status `ready` deltaP `49.19` edge `1.7176` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.6748` n `51` status `ready` deltaP `42.9191` edge `1.3279` maxDD `-3.2901`
- `news_risk_high->crypto_alt_4h` score `9.8763` n `48` status `ready` deltaP `34.0955` edge `0.7627` maxDD `-10.6913`
- `market_context_high->equity_4h` score `7.9995` n `51` status `ready` deltaP `35.6229` edge `0.457` maxDD `-1.229`
- `news_risk_high->crypto_major_4h` score `6.9138` n `48` status `ready` deltaP `25.6606` edge `0.9309` maxDD `-14.5799`
- `market_context_high->index_24h` score `6.469` n `51` status `ready` deltaP `42.8819` edge `0.2532` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0335` n `51` status `ready` deltaP `39.4914` edge `0.6026` maxDD `-3.3879`
- `news_risk_high->fx_4h` score `2.8512` n `48` status `ready` deltaP `34.3496` edge `0.0269` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6203` n `60` status `ready` deltaP `10.2395` edge `0.2785` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1333` n `51` status `ready` deltaP `21.5926` edge `0.0615` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8288` n `51` status `ready` deltaP `10.1415` edge `0.2872` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4239` n `51` status `ready` deltaP `7.1328` edge `0.2315` maxDD `-5.387`
- `news_risk_high->commodity_4h` score `1.4124` n `48` status `ready` deltaP `28.8618` edge `0.0275` maxDD `-0.4401`
- `news_risk_high->crypto_alt_1h` score `0.6984` n `60` status `ready` deltaP `0.8583` edge `0.1613` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.5099` n `60` status `ready` deltaP `9.2116` edge `0.008` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
