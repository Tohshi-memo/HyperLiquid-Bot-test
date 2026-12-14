# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T23:22:35.348460+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `901.2575` n `48` status `ready` deltaP `4.5139` edge `75.0747` maxDD `0.0`
- `news_risk_high->unknown_4h` score `751.1537` n `39` status `ready` deltaP `2.0638` edge `62.5896` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.6201` n `48` status `ready` deltaP `9.7561` edge `32.1533` maxDD `0.0`
- `market_context_high->unknown_1h` score `159.5424` n `48` status `ready` deltaP `3.2186` edge `13.2808` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `142.7773` n `39` status `ready` deltaP `-3.1784` edge `11.929` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.9782` n `48` status `ready` deltaP `36.4583` edge `1.2378` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.2241` n `48` status `ready` deltaP `32.2916` edge `1.3095` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.4792` n `48` status `ready` deltaP `22.2222` edge `0.889` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.3552` n `39` status `ready` deltaP `38.7287` edge `0.3264` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5935` n `48` status `ready` deltaP `31.504` edge `0.0274` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.4728` n `48` status `ready` deltaP `34.375` edge `0.1124` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.4378` n `48` status `ready` deltaP `21.6463` edge `0.0811` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.4089` n `48` status `ready` deltaP `23.6111` edge `0.2057` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `2.0792` n `39` status `ready` deltaP `24.6912` edge `0.0428` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.8572` n `48` status `ready` deltaP `23.4375` edge `0.0357` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6391` n `48` status `ready` deltaP `15.2071` edge `0.0778` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.5889` n `48` status `ready` deltaP `8.3333` edge `0.1633` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0499` n `39` status `ready` deltaP `17.4015` edge `0.0061` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8035` n `39` status `ready` deltaP `15.0993` edge `0.0355` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
