# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T22:07:32.803308+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12789`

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

- `news_risk_high->unknown_24h` score `839.1201` n `74` status `ready` deltaP `2.9514` edge `69.907` maxDD `0.0`
- `market_context_high->unknown_4h` score `145.5033` n `157` status `ready` deltaP `5.7004` edge `12.0962` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `66.2702` n `77` status `ready` deltaP `-0.9447` edge `5.5438` maxDD `-0.5323`
- `news_risk_high->unknown_1h` score `6.713` n `74` status `ready` deltaP `-3.8072` edge `0.6124` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.3808` n `77` status `ready` deltaP `33.6174` edge `0.5494` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `3.5909` n `77` status `ready` deltaP `16.8178` edge `0.4252` maxDD `-16.0462`
- `market_context_high->index_24h` score `3.1145` n `77` status `ready` deltaP `38.4087` edge `0.044` maxDD `-1.2412`
- `market_context_high->crypto_major_24h` score `3.0749` n `77` status `ready` deltaP `16.7208` edge `0.3043` maxDD `-9.7624`
- `market_context_high->metal_24h` score `1.529` n `77` status `ready` deltaP `18.1863` edge `0.1002` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.1054` n `157` status `ready` deltaP `13.9225` edge `0.1076` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.9446` n `74` status `ready` deltaP `22.9072` edge `-0.0329` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9374` n `74` status `ready` deltaP `18.1855` edge `0.0001` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8644` n `157` status `ready` deltaP `16.9547` edge `0.0215` maxDD `-2.3332`
- `news_risk_high->fx_4h` score `0.7697` n `74` status `ready` deltaP `17.7406` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5371` n `157` status `ready` deltaP `11.7941` edge `0.0128` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.3577` n `169` status `ready` deltaP `12.8008` edge `0.0065` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0647` n `169` status `ready` deltaP `11.232` edge `0.0021` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0535` n `74` status `ready` deltaP `4.9725` edge `-0.0027` maxDD `-0.221`
- `risk_on_high->metal_1h` score `-0.1` n `40` status `ready` deltaP `4.1617` edge `-0.0021` maxDD `-0.4105`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
