# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T01:37:28.143384+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `720.3804` n `39` status `ready` deltaP `-0.2228` edge `60.0404` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `551.2804` n `52` status `ready` deltaP `3.125` edge `45.9192` maxDD `0.0`
- `market_context_high->unknown_4h` score `217.7399` n `57` status `ready` deltaP `5.7151` edge `18.1174` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `72.1761` n `57` status `ready` deltaP `4.1444` edge `5.9941` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.5662` n `52` status `ready` deltaP `28.9931` edge `1.1039` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.4096` n `52` status `ready` deltaP `32.5721` edge `1.0097` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.5382` n `52` status `ready` deltaP `13.6885` edge `0.6169` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1211` n `57` status `ready` deltaP `13.4601` edge `0.2568` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.7804` n `52` status `ready` deltaP `19.2174` edge `0.1506` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.1958` n `52` status `ready` deltaP `20.1923` edge `0.0871` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.1288` n `57` status `ready` deltaP `7.9697` edge `0.4853` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6468` n `57` status `ready` deltaP `15.7521` edge `0.057` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5571` n `39` status `ready` deltaP `20.8803` edge `0.0247` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4879` n `57` status `ready` deltaP `12.6431` edge `0.0823` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4149` n `57` status `ready` deltaP `19.7208` edge `0.0176` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1914` n `39` status `ready` deltaP `19.0627` edge `0.0588` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0632` n `52` status `ready` deltaP `22.7698` edge `0.0217` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.842` n `39` status `ready` deltaP `15.2674` edge `0.003` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.631` n `57` status `ready` deltaP `3.7452` edge `0.1238` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4033` n `57` status `ready` deltaP `13.7751` edge `0.0015` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
