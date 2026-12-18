# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T20:52:30.032268+00:00`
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

- `news_risk_high->unknown_4h` score `964.0585` n `39` status `ready` deltaP `8.8983` edge `80.2861` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `571.3958` n `36` status `ready` deltaP `5.3726` edge `47.5805` maxDD `0.0`
- `news_risk_high->unknown_24h` score `273.6323` n `39` status `ready` deltaP `-2.3197` edge `22.8279` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `267.5096` n `36` status `ready` deltaP `6.5022` edge `22.2683` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.9727` n `39` status `ready` deltaP `10.3484` edge `4.3625` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2082` n `36` status `ready` deltaP `18.8427` edge `0.6244` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.7799` n `36` status `ready` deltaP `15.7038` edge `0.4851` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.8353` n `36` status `ready` deltaP `29.4968` edge `0.0607` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6997` n `36` status `ready` deltaP `20.0799` edge `0.1763` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4777` n `36` status `ready` deltaP `27.5274` edge `0.0475` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.3032` n `36` status `ready` deltaP `19.8922` edge `0.097` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.2536` n `36` status `ready` deltaP `19.3577` edge `0.1006` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.2945` n `36` status `ready` deltaP `15.3961` edge `0.027` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2564` n `39` status `ready` deltaP `19.1313` edge `0.0113` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0047` n `36` status `ready` deltaP `7.9909` edge `0.0626` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9236` n `39` status `ready` deltaP `15.9583` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.62` n `39` status `ready` deltaP `19.0375` edge `-0.0212` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2787` n `39` status `ready` deltaP `8.8997` edge `0.0021` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1801` n `36` status `ready` deltaP `-11.2634` edge `0.1256` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.2013` n `39` status `ready` deltaP `3.2901` edge `-0.0146` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
