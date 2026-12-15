# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T03:52:29.150211+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8793`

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

- `market_context_high->unknown_24h` score `821.8936` n `48` status `ready` deltaP `4.3403` edge `68.4622` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.8751` n `39` status `ready` deltaP `2.5211` edge `62.48` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.3415` n `48` status `ready` deltaP `10.2134` edge `32.0437` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2237` n `48` status `ready` deltaP `3.0689` edge `13.4219` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `63.4134` n `39` status `ready` deltaP `-3.352` edge `5.3165` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.6833` n `48` status `ready` deltaP `38.5417` edge `1.366` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.718` n `48` status `ready` deltaP `34.2014` edge `1.3601` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.5287` n `48` status `ready` deltaP `24.4791` edge `1.0085` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.669` n `39` status `ready` deltaP `41.8537` edge `0.3458` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6718` n `48` status `ready` deltaP `36.8056` edge `0.1217` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6313` n `48` status `ready` deltaP `31.9613` edge `0.0275` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.5187` n `48` status `ready` deltaP `10.9248` edge `0.2235` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4939` n `48` status `ready` deltaP `23.6111` edge `0.2166` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.4076` n `48` status `ready` deltaP `21.4939` edge `0.0796` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `2.049` n `39` status `ready` deltaP `24.5388` edge `0.0413` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.0096` n `48` status `ready` deltaP `24.6528` edge `0.0403` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.717` n `48` status `ready` deltaP `15.5065` edge `0.0823` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0877` n `39` status `ready` deltaP `17.8588` edge `0.0062` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `1.0021` n `48` status `ready` deltaP `2.3374` edge `0.3784` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9742` n `39` status `ready` deltaP `17.6908` edge `0.0401` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
