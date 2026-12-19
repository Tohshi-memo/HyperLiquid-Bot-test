# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T00:37:37.837519+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5391`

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

- `news_risk_high->unknown_4h` score `942.0775` n `39` status `ready` deltaP `8.7711` edge `78.4552` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `554.4113` n `36` status `ready` deltaP `6.0659` edge `46.1605` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.9101` n `37` status `ready` deltaP `6.5383` edge `21.4681` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `256.6478` n `39` status `ready` deltaP `-1.6264` edge `21.4079` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.8067` n `39` status `ready` deltaP `9.934` edge `4.2681` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `7.6586` n `36` status `ready` deltaP `17.2829` edge `0.589` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.6029` n `36` status `ready` deltaP `15.8771` edge `0.4692` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.5833` n `37` status `ready` deltaP `27.3224` edge `0.0542` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.4812` n `36` status `ready` deltaP `21.4375` edge `0.1057` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.3158` n `36` status `ready` deltaP `20.0655` edge `0.0969` maxDD `-1.348`
- `market_context_high->index_24h` score `2.2688` n `36` status `ready` deltaP `25.621` edge `0.0428` maxDD `-0.2963`
- `market_context_high->equity_24h` score `2.0366` n `36` status `ready` deltaP `19.9066` edge `0.1222` maxDD `-5.1486`
- `market_context_high->commodity_1h` score `1.3617` n `37` status `ready` deltaP `16.2203` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2609` n `39` status `ready` deltaP `19.2034` edge `0.0112` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.8356` n `39` status `ready` deltaP `14.9625` edge `0.0045` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8016` n `37` status `ready` deltaP `5.9534` edge `0.0594` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.6282` n `39` status `ready` deltaP `19.2108` edge `-0.0213` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2678` n `39` status `ready` deltaP `8.675` edge `0.0022` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.0916` n `37` status `ready` deltaP `-9.8468` edge `0.1275` maxDD `-1.2215`
- `market_context_high->metal_4h` score `-0.1637` n `37` status `ready` deltaP `4.1653` edge `-0.0149` maxDD `-1.0417`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
