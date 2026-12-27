# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T19:52:34.083332+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12903`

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

- `news_risk_high->unknown_24h` score `870.3506` n `74` status `ready` deltaP `3.9931` edge `72.5026` maxDD `0.0`
- `market_context_high->unknown_4h` score `112.0002` n `148` status `ready` deltaP `5.3518` edge `9.3066` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.899` n `68` status `ready` deltaP `33.6295` edge `0.5925` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `6.4513` n `68` status `ready` deltaP `24.1932` edge `0.6144` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `5.0816` n `68` status `ready` deltaP `16.8301` edge `0.4708` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0285` n `68` status `ready` deltaP `37.214` edge `0.0448` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6264` n `68` status `ready` deltaP `17.5143` edge `0.1128` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.4454` n `148` status `ready` deltaP `16.4634` edge `0.119` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.1356` n `74` status `ready` deltaP `24.4697` edge `-0.0274` maxDD `-0.2877`
- `risk_on_high->metal_1h` score `0.8992` n `31` status `ready` deltaP `18.0558` edge `0.0091` maxDD `-0.1355`
- `risk_on_and_context->metal_1h` score `0.8992` n `31` status `ready` deltaP `18.0558` edge `0.0091` maxDD `-0.1355`
- `news_risk_high->fx_4h` score `0.889` n `74` status `ready` deltaP `19.1125` edge `0.0046` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8648` n `74` status `ready` deltaP `17.7282` edge `-0.0029` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8422` n `148` status `ready` deltaP `17.0526` edge `0.019` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7347` n `74` status `ready` deltaP `12.7569` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.6191` n `160` status `ready` deltaP `15.7373` edge `0.0087` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.5327` n `148` status `ready` deltaP `11.6637` edge `0.0133` maxDD `-0.7333`
- `risk_on_high->commodity_1h` score `0.3049` n `31` status `ready` deltaP `9.3297` edge `-0.003` maxDD `-0.275`
- `risk_on_and_context->commodity_1h` score `0.3049` n `31` status `ready` deltaP `9.3297` edge `-0.003` maxDD `-0.275`
- `market_context_high->index_1h` score `0.117` n `160` status `ready` deltaP `11.9012` edge `0.002` maxDD `-0.7271`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
