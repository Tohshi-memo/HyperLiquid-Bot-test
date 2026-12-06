# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T22:52:25.910231+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5827`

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

- `market_context_high->unknown_4h` score `858.2705` n `36` status `ready` deltaP `4.1159` edge `71.4951` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.9602` n `36` status `ready` deltaP `2.5282` edge `19.3218` maxDD `-0.3575`
- `news_risk_high->crypto_major_24h` score `87.3655` n `31` status `ready` deltaP `44.6069` edge `7.2245` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2085` n `31` status `ready` deltaP `52.8226` edge `6.0457` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.7094` n `36` status `ready` deltaP `67.1875` edge `4.6112` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.284` n `36` status `ready` deltaP `62.5` edge `4.107` maxDD `0.0`
- `market_context_high->equity_24h` score `30.6752` n `36` status `ready` deltaP `41.3194` edge `2.2808` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.5963` n `36` status `ready` deltaP `53.6246` edge `1.7806` maxDD `-0.0727`
- `news_risk_high->equity_24h` score `20.4128` n `31` status `ready` deltaP `41.3194` edge `1.4256` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `20.3652` n `36` status `ready` deltaP `49.6951` edge `1.3658` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.8159` n `53` status `ready` deltaP `33.7609` edge `1.0728` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1251` n `53` status `ready` deltaP `30.8272` edge `0.8012` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `9.8901` n `36` status `ready` deltaP `25.1736` edge `0.7487` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.0595` n `36` status `ready` deltaP `38.3468` edge `0.4248` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8705` n `36` status `ready` deltaP `47.9167` edge `0.2531` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2349` n `36` status `ready` deltaP `18.6793` edge `0.4631` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4043` n `36` status `ready` deltaP `16.4338` edge `0.3886` maxDD `-1.8238`
- `news_risk_high->index_24h` score `4.3693` n `31` status `ready` deltaP `38.2393` edge `0.1234` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.5115` n `31` status `ready` deltaP `36.9792` edge `0.0461` maxDD `0.0`
- `news_risk_high->commodity_24h` score `3.3568` n `31` status `ready` deltaP `32.7004` edge `0.0996` maxDD `-0.6961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
