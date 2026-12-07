# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T22:22:38.278043+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5980`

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

- `news_risk_high->crypto_major_24h` score `90.8739` n `53` status `ready` deltaP `58.7162` edge `7.4228` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2667` n `53` status `ready` deltaP `58.2911` edge `6.0141` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.2933` n `53` status `ready` deltaP `46.3327` edge `1.5661` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3505` n `53` status `ready` deltaP `33.8273` edge `1.1169` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4143` n `53` status `ready` deltaP `31.817` edge `0.8187` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.593` n `53` status `ready` deltaP `47.5655` edge `0.1632` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.7637` n `53` status `ready` deltaP `27.1966` edge `0.1827` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.427` n `53` status `ready` deltaP `39.3958` edge `0.0472` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9502` n `53` status `ready` deltaP `36.3517` edge `0.0218` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.9386` n `53` status `ready` deltaP `35.0283` edge `0.0156` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.8578` n `53` status `ready` deltaP `12.1427` edge `0.2856` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.554` n `53` status `ready` deltaP `4.5806` edge `0.1577` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.4102` n `53` status `ready` deltaP `5.3751` edge `0.178` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1439` n `53` status `ready` deltaP `19.0632` edge `0.0032` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0632` n `53` status `ready` deltaP `15.3175` edge `0.0134` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1673` n `53` status `ready` deltaP `5.3751` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2994` n `53` status `ready` deltaP `0.9745` edge `-0.0002` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4715` n `53` status `ready` deltaP `-0.2542` edge `0.0201` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6586` n `53` status `ready` deltaP `-5.3158` edge `-0.0027` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1462` n `53` status `ready` deltaP `-3.6853` edge `0.0168` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
