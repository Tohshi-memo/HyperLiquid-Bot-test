# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T21:07:34.786729+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5217`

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

- `news_risk_high->unknown_4h` score `964.0249` n `39` status `ready` deltaP `8.8983` edge `80.2833` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `571.4637` n `36` status `ready` deltaP `5.5459` edge `47.585` maxDD `0.0`
- `news_risk_high->unknown_24h` score `273.7002` n `39` status `ready` deltaP `-2.1464` edge `22.8324` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `267.3648` n `36` status `ready` deltaP `6.5369` edge `22.256` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.8278` n `39` status `ready` deltaP `10.3831` edge `4.3502` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2293` n `36` status `ready` deltaP `19.016` edge `0.625` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.8393` n `36` status `ready` deltaP `15.8771` edge `0.4889` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.8463` n `36` status `ready` deltaP `29.5742` edge `0.0611` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6925` n `36` status `ready` deltaP `20.0799` edge `0.1757` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4765` n `36` status `ready` deltaP `27.5274` edge `0.0474` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.302` n `36` status `ready` deltaP `19.8922` edge `0.0969` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.2759` n `36` status `ready` deltaP `19.5311` edge `0.1013` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.2872` n `36` status `ready` deltaP `15.3194` edge `0.0269` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2576` n `39` status `ready` deltaP `19.1313` edge `0.0114` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0035` n `36` status `ready` deltaP `7.9909` edge `0.0625` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9236` n `39` status `ready` deltaP `15.9583` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6192` n `39` status `ready` deltaP `19.0375` edge `-0.0213` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2841` n `39` status `ready` deltaP `8.9744` edge `0.0023` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1809` n `36` status `ready` deltaP `-11.2634` edge `0.1255` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.2021` n `39` status `ready` deltaP `3.2901` edge `-0.0147` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
