# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T20:22:34.314595+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `90.0946` n `53` status `ready` deltaP `57.3298` edge `7.3671` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.9049` n `53` status `ready` deltaP `58.1178` edge `5.9851` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.4264` n `53` status `ready` deltaP `44.9462` edge `1.5031` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.0364` n `53` status `ready` deltaP `33.0663` edge `1.0958` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3061` n `53` status `ready` deltaP `31.6648` edge `0.8107` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3909` n `53` status `ready` deltaP `46.179` edge `0.1556` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3509` n `53` status `ready` deltaP `38.9392` edge `0.0439` maxDD `-0.2737`
- `news_risk_high->commodity_24h` score `3.2964` n `53` status `ready` deltaP `25.8101` edge `0.153` maxDD `-0.6961`
- `news_risk_high->fx_4h` score `2.9612` n `53` status `ready` deltaP `36.5039` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.7653` n `53` status `ready` deltaP `33.6418` edge `0.0104` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.6899` n `53` status `ready` deltaP `11.5439` edge `0.2756` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.8512` n `53` status `ready` deltaP `4.2762` edge `0.1845` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3022` n `53` status `ready` deltaP `4.926` edge `0.172` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2905` n `53` status `ready` deltaP `20.2809` edge `0.0073` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0117` n `53` status `ready` deltaP `14.7187` edge `0.0131` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1553` n `53` status `ready` deltaP `5.2254` edge `0.005` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1919` n `53` status `ready` deltaP `-0.2542` edge `0.0434` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2443` n `53` status `ready` deltaP `1.5733` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6501` n `53` status `ready` deltaP `-5.1661` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2354` n `53` status `ready` deltaP `-5.0718` edge `0.0146` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
