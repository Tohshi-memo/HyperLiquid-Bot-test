# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T11:07:30.674306+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8808`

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

- `market_context_high->unknown_24h` score `1048.4606` n `31` status `ready` deltaP `3.9931` edge `87.3451` maxDD `0.0`
- `news_risk_high->unknown_4h` score `850.5316` n `39` status `ready` deltaP `4.8077` edge `70.8528` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.306` n `39` status `ready` deltaP `-3.6992` edge `52.5599` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `297.7508` n `33` status `ready` deltaP `9.4697` edge `24.7557` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.3444` n `33` status `ready` deltaP `5.5072` edge `17.3445` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.6467` n `31` status `ready` deltaP `27.0441` edge `1.1896` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.4447` n `31` status `ready` deltaP `25.1344` edge `1.0311` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.404` n `31` status `ready` deltaP `24.1488` edge `0.5412` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.1403` n `31` status `ready` deltaP `28.2146` edge `0.1987` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0697` n `31` status `ready` deltaP `39.9474` edge `0.2905` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2878` n `31` status `ready` deltaP `32.2077` edge `0.0838` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.2039` n `39` status `ready` deltaP `32.9995` edge `0.217` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5949` n `33` status `ready` deltaP `26.1704` edge `0.0648` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.5117` n `39` status `ready` deltaP `20.1181` edge `0.026` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2529` n `33` status `ready` deltaP `16.6852` edge `0.0897` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2228` n `39` status `ready` deltaP `19.3832` edge `0.0073` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0394` n `33` status `ready` deltaP `18.3134` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6455` n `33` status `ready` deltaP `11.9596` edge `0.0324` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3823` n `39` status `ready` deltaP `9.4591` edge `0.0191` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3278` n `39` status `ready` deltaP `9.2738` edge `0.0059` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
