# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T08:37:47.432392+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11686`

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

- `news_risk_high->unknown_24h` score `651.0762` n `74` status `ready` deltaP `2.2569` edge `54.2413` maxDD `0.0`
- `market_context_high->unknown_24h` score `597.7743` n `116` status `ready` deltaP `1.3948` edge `49.8096` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `142.9331` n `58` status `ready` deltaP `10.2134` edge `11.843` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `142.9331` n `58` status `ready` deltaP `10.2134` edge `11.843` maxDD `0.0`
- `market_context_high->unknown_4h` score `63.1733` n `196` status `ready` deltaP `5.6216` edge `5.2359` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `1.0095` n `74` status `ready` deltaP `-4.5557` edge `0.1421` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `0.9962` n `74` status `ready` deltaP `18.1855` edge `0.005` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.718` n `74` status `ready` deltaP `22.0392` edge `-0.046` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.496` n `74` status `ready` deltaP `14.8442` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4533` n `74` status `ready` deltaP `9.4635` edge `0.0005` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.143` n `74` status `ready` deltaP `6.3198` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0475` n `58` status `ready` deltaP `8.9728` edge `-0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0475` n `58` status `ready` deltaP `8.9728` edge `-0.0003` maxDD `-0.2748`
- `news_risk_high->crypto_alt_1h` score `-0.2227` n `74` status `ready` deltaP `5.5511` edge `0.033` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.2273` n `208` status `ready` deltaP `6.6991` edge `-0.0005` maxDD `-0.8642`
- `risk_on_high->fx_1h` score `-0.2573` n `58` status `ready` deltaP `2.101` edge `0.0004` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2573` n `58` status `ready` deltaP `2.101` edge `0.0004` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3302` n `74` status `ready` deltaP `-2.2536` edge `-0.0001` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3552` n `208` status `ready` deltaP `2.9796` edge `-0.001` maxDD `-0.486`
- `news_risk_high->commodity_24h` score `-0.4511` n `74` status `ready` deltaP `9.6377` edge `0.1062` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
