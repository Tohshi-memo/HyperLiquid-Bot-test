# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T12:52:36.665423+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `967.4307` n `39` status `ready` deltaP `7.5516` edge `80.5761` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `588.3469` n `34` status `ready` deltaP `3.6458` edge `49.0046` maxDD `0.0`
- `news_risk_high->unknown_24h` score `381.2986` n `39` status `ready` deltaP `-4.0465` edge `31.8116` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.2749` n `36` status `ready` deltaP `5.7884` edge `22.0035` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.738` n `39` status `ready` deltaP `9.6346` edge `4.0977` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.9002` n `34` status `ready` deltaP `20.578` edge `0.6705` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.6675` n `34` status `ready` deltaP `14.1851` edge `0.456` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `3.6993` n `34` status `ready` deltaP `27.4918` edge `0.1462` maxDD `-0.6963`
- `market_context_high->crypto_alt_1h` score `3.0022` n `36` status `ready` deltaP `29.8736` edge `0.0721` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.9061` n `34` status `ready` deltaP `19.4955` edge `0.1974` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6246` n `34` status `ready` deltaP `29.2279` edge `0.0484` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2208` n `34` status `ready` deltaP `18.3211` edge `0.1047` maxDD `-1.6753`
- `market_context_high->commodity_1h` score `1.4729` n `36` status `ready` deltaP `16.9661` edge `0.0314` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4407` n `36` status `ready` deltaP `11.416` edge `0.0761` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2523` n `39` status `ready` deltaP `19.051` edge `0.0115` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.9153` n `39` status `ready` deltaP `22.062` edge `-0.0035` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.9027` n `39` status `ready` deltaP `15.8771` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2982` n `39` status `ready` deltaP `9.1241` edge `0.0031` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2231` n `36` status `ready` deltaP `-9.8239` edge `0.1677` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0821` n `39` status `ready` deltaP `6.7152` edge `-0.0011` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
