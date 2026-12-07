# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T00:07:32.398543+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5937`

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

- `news_risk_high->crypto_major_24h` score `90.4916` n `36` status `ready` deltaP `47.7431` edge `7.4641` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.5992` n `36` status `ready` deltaP `54.1667` edge `6.0693` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.767` n `31` status `ready` deltaP `67.1875` edge `4.616` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.2192` n `31` status `ready` deltaP `62.5` edge `4.1016` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1448` n `31` status `ready` deltaP `41.3194` edge `2.2366` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.463` n `31` status `ready` deltaP `53.9388` edge `1.7674` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.7212` n `31` status `ready` deltaP `50.3049` edge `1.3914` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.4644` n `36` status `ready` deltaP `41.3194` edge `1.4299` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.0677` n `53` status `ready` deltaP `34.5231` edge `1.0887` maxDD `-3.3902`
- `market_context_high->commodity_24h` score `13.1262` n `31` status `ready` deltaP `35.9263` edge `0.9077` maxDD `-1.9354`
- `news_risk_high->crypto_alt_4h` score `11.2819` n `53` status `ready` deltaP `31.437` edge `0.8102` maxDD `-3.0365`
- `market_context_high->equity_4h` score `7.5244` n `31` status `ready` deltaP `38.213` edge `0.3811` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7193` n `31` status `ready` deltaP `47.9167` edge `0.2405` maxDD `0.0`
- `news_risk_high->index_24h` score `4.6233` n `36` status `ready` deltaP `39.5834` edge `0.1356` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.4949` n `36` status `ready` deltaP `36.1111` edge `0.0505` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.4035` n `31` status `ready` deltaP `16.2304` edge `0.3962` maxDD `-2.7775`
- `news_risk_high->fx_4h` score `3.2713` n `53` status `ready` deltaP `39.6313` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.2429` n `53` status `ready` deltaP `38.5642` edge `0.0374` maxDD `-0.2737`
- `market_context_high->crypto_alt_1h` score `3.1983` n `31` status `ready` deltaP `17.061` edge `0.3441` maxDD `-1.8238`
- `news_risk_high->crypto_major_1h` score `2.7439` n `53` status `ready` deltaP `11.5439` edge `0.2801` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
