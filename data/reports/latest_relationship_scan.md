# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T21:37:33.757110+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12825`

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

- `news_risk_high->unknown_24h` score `846.0892` n `74` status `ready` deltaP `3.125` edge `70.4866` maxDD `0.0`
- `market_context_high->unknown_4h` score `148.6473` n `155` status `ready` deltaP `5.6264` edge `12.3587` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `36.9538` n `75` status `ready` deltaP `-0.875` edge `3.1003` maxDD `-0.5323`
- `market_context_high->equity_24h` score `6.4299` n `75` status `ready` deltaP `33.375` edge `0.5551` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `4.228` n `75` status `ready` deltaP `18.8264` edge `0.4649` maxDD `-16.0462`
- `news_risk_high->unknown_1h` score `4.0298` n `74` status `ready` deltaP `-3.8072` edge `0.3888` maxDD `-1.2083`
- `market_context_high->crypto_major_24h` score `3.4856` n `75` status `ready` deltaP `16.5139` edge `0.3399` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0765` n `75` status `ready` deltaP `37.9931` edge `0.0436` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.5615` n `75` status `ready` deltaP `18.0834` edge `0.1036` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.1291` n `155` status `ready` deltaP `13.874` edge `0.1099` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.9844` n `74` status `ready` deltaP `23.2545` edge `-0.0319` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.9159` n `155` status `ready` deltaP `17.6279` edge `0.0213` maxDD `-2.3332`
- `news_risk_high->metal_4h` score `0.9022` n `74` status `ready` deltaP `17.8807` edge `-0.0008` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7953` n `74` status `ready` deltaP `18.0455` edge `0.0039` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6868` n `74` status `ready` deltaP `12.1581` edge `0.002` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.526` n `155` status `ready` deltaP `11.6552` edge `0.0128` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.4271` n `167` status `ready` deltaP `13.6228` edge `0.0068` maxDD `-0.9622`
- `risk_on_high->metal_1h` score `0.2259` n `38` status `ready` deltaP `7.3196` edge `-0.0006` maxDD `-0.3499`
- `risk_on_and_context->metal_1h` score `0.2259` n `38` status `ready` deltaP `7.3196` edge `-0.0006` maxDD `-0.3499`
- `news_risk_high->metal_1h` score `0.0527` n `74` status `ready` deltaP `4.9725` edge `-0.0028` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
