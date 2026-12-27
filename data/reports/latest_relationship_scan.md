# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T09:37:44.011848+00:00`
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

- `news_risk_high->unknown_24h` score `984.4193` n `64` status `ready` deltaP `6.7708` edge `81.9898` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.5437` n `113` status `ready` deltaP `3.9256` edge `4.6114` maxDD `-0.3812`
- `market_context_high->equity_24h` score `7.7909` n `58` status `ready` deltaP `33.2435` edge `0.6694` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.3214` n `74` status `ready` deltaP `-4.1066` edge `0.4151` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.037` n `58` status `ready` deltaP `36.2547` edge `0.0519` maxDD `-1.2412`
- `market_context_high->crypto_alt_24h` score `2.6157` n `58` status `ready` deltaP `20.5041` edge `0.6731` maxDD `-32.9558`
- `market_context_high->equity_4h` score `2.2113` n `113` status `ready` deltaP `21.5667` edge `0.1488` maxDD `-5.9976`
- `market_context_high->crypto_major_24h` score `2.1179` n `58` status `ready` deltaP `10.8297` edge `0.5457` maxDD `-22.7103`
- `news_risk_high->metal_24h` score `1.6736` n `64` status `ready` deltaP `29.5139` edge `-0.0162` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.8636` n `58` status `ready` deltaP `12.5419` edge `0.1249` maxDD `-3.4907`
- `news_risk_high->fx_4h` score `0.7513` n `74` status `ready` deltaP `17.4357` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.4586` n `113` status `ready` deltaP `12.1667` edge `0.0196` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.4569` n `125` status `ready` deltaP `13.7102` edge `0.0087` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.3012` n `113` status `ready` deltaP `8.5002` edge `0.0151` maxDD `-0.7333`
- `market_context_high->crypto_alt_4h` score `0.1948` n `113` status `ready` deltaP `7.429` edge `0.0947` maxDD `-6.2396`
- `news_risk_high->metal_1h` score `0.0939` n `74` status `ready` deltaP `5.721` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0505` n `125` status `ready` deltaP `11.0994` edge `0.0018` maxDD `-0.7271`
- `market_context_high->fx_24h` score `-0.1013` n `58` status `ready` deltaP `9.6504` edge `0.0023` maxDD `-1.7031`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
