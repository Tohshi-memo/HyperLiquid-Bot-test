# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T21:52:44.820427+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5333`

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

- `news_risk_high->unknown_4h` score `963.5929` n `39` status `ready` deltaP `8.8983` edge `80.2473` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `571.1494` n `36` status `ready` deltaP `5.8925` edge `47.5565` maxDD `0.0`
- `news_risk_high->unknown_24h` score `273.3859` n `39` status `ready` deltaP `-1.7998` edge `22.8039` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `258.4944` n `37` status `ready` deltaP `6.9874` edge `21.5138` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.391` n `39` status `ready` deltaP `10.3831` edge `4.3138` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.1931` n `36` status `ready` deltaP `18.6693` edge `0.6243` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.93` n `36` status `ready` deltaP `16.0504` edge `0.4953` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.6349` n `37` status `ready` deltaP `27.6218` edge `0.0565` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.6001` n `36` status `ready` deltaP `20.0799` edge `0.168` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4404` n `36` status `ready` deltaP `27.1808` edge `0.0467` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3331` n `36` status `ready` deltaP `20.051` edge `0.1026` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.2972` n `36` status `ready` deltaP `19.8922` edge `0.0965` maxDD `-1.348`
- `market_context_high->commodity_1h` score `1.3461` n `37` status `ready` deltaP `16.0706` edge `0.0268` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2564` n `39` status `ready` deltaP `19.1313` edge `0.0113` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9901` n `36` status `ready` deltaP `7.8386` edge `0.0624` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.8981` n `39` status `ready` deltaP `15.6539` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6161` n `39` status `ready` deltaP `19.0375` edge `-0.0217` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2841` n `39` status `ready` deltaP `8.9744` edge `0.0023` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1949` n `36` status `ready` deltaP `-11.2634` edge `0.1237` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.2108` n `39` status `ready` deltaP `3.1378` edge `-0.0148` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
