# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T20:37:33.349793+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5667`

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

- `news_risk_high->unknown_4h` score `964.5169` n `39` status `ready` deltaP `8.8983` edge `80.3243` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `571.4906` n `36` status `ready` deltaP `5.3726` edge `47.5884` maxDD `0.0`
- `news_risk_high->unknown_24h` score `273.7271` n `39` status `ready` deltaP `-2.3197` edge `22.8358` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `268.0676` n `36` status `ready` deltaP `6.5022` edge `22.3148` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `53.5307` n `39` status `ready` deltaP `10.3484` edge `4.409` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.1883` n `36` status `ready` deltaP `18.6693` edge `0.6239` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.7228` n `36` status `ready` deltaP `15.5305` edge `0.4815` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.8161` n `36` status `ready` deltaP `29.3473` edge `0.0601` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7081` n `36` status `ready` deltaP `20.0799` edge `0.177` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4789` n `36` status `ready` deltaP `27.5274` edge `0.0476` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.3044` n `36` status `ready` deltaP `19.8922` edge `0.0971` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.2313` n `36` status `ready` deltaP `19.1844` edge `0.0999` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3077` n `36` status `ready` deltaP `15.5456` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2552` n `39` status `ready` deltaP `19.1313` edge `0.0112` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0192` n `36` status `ready` deltaP `8.1431` edge `0.0628` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9248` n `39` status `ready` deltaP `15.9583` edge `0.0053` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6207` n `39` status `ready` deltaP `19.0375` edge `-0.0211` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2694` n `39` status `ready` deltaP `8.7502` edge `0.0019` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1786` n `36` status `ready` deltaP `-11.2634` edge `0.1258` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1918` n `39` status `ready` deltaP `3.4423` edge `-0.0144` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
