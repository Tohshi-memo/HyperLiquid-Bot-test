# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T02:22:23.926027+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5891`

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

- `news_risk_high->crypto_major_24h` score `91.1603` n `45` status `ready` deltaP `51.6319` edge `7.4939` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.6885` n `45` status `ready` deltaP `55.8333` edge `5.9823` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.4017` n `45` status `ready` deltaP `37.2223` edge `1.2192` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3823` n `53` status `ready` deltaP `35.5902` edge `1.1078` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4597` n `53` status `ready` deltaP `32.5041` edge `0.8179` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.5111` n `45` status `ready` deltaP `39.2014` edge `0.1288` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3603` n `53` status `ready` deltaP `39.3264` edge `0.0421` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2605` n `53` status `ready` deltaP `39.6313` edge `0.0258` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.8371` n `45` status `ready` deltaP `32.5` edge `0.024` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.7715` n `53` status `ready` deltaP `11.5439` edge `0.2824` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.8905` n `45` status `ready` deltaP `19.8611` edge `0.0755` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.403` n `53` status `ready` deltaP `5.2254` edge `0.1784` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3287` n `53` status `ready` deltaP `20.8036` edge `0.007` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.82` n `53` status `ready` deltaP `12.7726` edge `0.0101` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3385` n `53` status `ready` deltaP `7.3212` edge `0.0063` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `0.0805` n `53` status `ready` deltaP `-1.1332` edge `0.073` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.1736` n `53` status `ready` deltaP `2.3218` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6752` n `53` status `ready` deltaP `-2.0506` edge `0.0151` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7926` n `53` status `ready` deltaP `-7.5613` edge `-0.0049` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-0.9184` n `45` status `ready` deltaP `-5.2084` edge `0.016` maxDD `-0.9215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
