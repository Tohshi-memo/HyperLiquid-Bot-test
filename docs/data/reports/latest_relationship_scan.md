# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T00:07:56.956808+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5281`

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

- `news_risk_high->unknown_4h` score `949.1589` n `39` status `ready` deltaP `8.9236` edge `79.0443` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `558.6485` n `36` status `ready` deltaP `6.0659` edge `46.5136` maxDD `0.0`
- `news_risk_high->unknown_24h` score `260.885` n `39` status `ready` deltaP `-1.6264` edge `21.761` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `257.9773` n `37` status `ready` deltaP `6.8377` edge `21.4717` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `51.8739` n `39` status `ready` deltaP `10.2334` edge `4.2717` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.7811` n `36` status `ready` deltaP `17.6295` edge `0.5969` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.7332` n `36` status `ready` deltaP `16.0504` edge `0.4789` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.6313` n `37` status `ready` deltaP `27.6218` edge `0.0562` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.4764` n `36` status `ready` deltaP `21.4375` edge `0.1053` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.3158` n `36` status `ready` deltaP `20.0655` edge `0.0969` maxDD `-1.348`
- `market_context_high->index_24h` score `2.3086` n `36` status `ready` deltaP `25.9676` edge `0.0438` maxDD `-0.2963`
- `market_context_high->equity_24h` score `2.1494` n `36` status `ready` deltaP `19.9066` edge `0.1316` maxDD `-5.1486`
- `market_context_high->commodity_1h` score `1.3736` n `37` status `ready` deltaP `16.37` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2609` n `39` status `ready` deltaP `19.2034` edge `0.0112` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9678` n `36` status `ready` deltaP `7.605` edge `0.0621` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.838` n `39` status `ready` deltaP `14.9625` edge `0.0047` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6282` n `39` status `ready` deltaP `19.2108` edge `-0.0213` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2678` n `39` status `ready` deltaP `8.675` edge `0.0022` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.2009` n `36` status `ready` deltaP `9.1132` edge `-0.0176` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.2253` n `39` status `ready` deltaP `2.9042` edge `-0.0151` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
