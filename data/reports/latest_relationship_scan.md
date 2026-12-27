# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T18:22:30.315044+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13002`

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

- `news_risk_high->unknown_24h` score `891.0644` n `74` status `ready` deltaP `5.0347` edge `74.2218` maxDD `0.0`
- `market_context_high->unknown_4h` score `52.5652` n `142` status `ready` deltaP `5.0949` edge `4.3554` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `7.5158` n `63` status `ready` deltaP `23.8343` edge `0.7055` maxDD `-16.0462`
- `market_context_high->equity_24h` score `6.9843` n `63` status `ready` deltaP `32.9861` edge `0.6039` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `5.8925` n `63` status `ready` deltaP `16.1211` edge `0.5431` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.013` n `63` status `ready` deltaP `36.8552` edge `0.0459` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.7254` n `142` status `ready` deltaP `18.9282` edge `0.1259` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.6484` n `63` status `ready` deltaP `17.0387` edge `0.1178` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.2658` n `74` status `ready` deltaP `25.5114` edge `-0.0235` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.967` n `74` status `ready` deltaP `20.0272` edge `0.005` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9476` n `74` status `ready` deltaP `18.6429` edge `-0.0021` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8187` n `142` status `ready` deltaP `16.968` edge `0.0176` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6587` n `142` status `ready` deltaP `13.1484` edge `0.0139` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5433` n `154` status `ready` deltaP `14.9409` edge `0.0077` maxDD `-0.9622`
- `news_risk_high->metal_1h` score `0.0527` n `74` status `ready` deltaP `4.9725` edge `-0.0028` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0469` n `154` status `ready` deltaP `11.039` edge `0.0019` maxDD `-0.7271`
- `market_context_high->crypto_alt_4h` score `-0.0159` n `142` status `ready` deltaP `6.7009` edge `0.082` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.3191` n `63` status `ready` deltaP `3.9931` edge `0.0039` maxDD `-1.0474`
- `news_risk_high->index_1h` score `-0.3652` n `74` status `ready` deltaP `-2.7027` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
