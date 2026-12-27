# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T16:37:30.681529+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13074`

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

- `news_risk_high->unknown_24h` score `909.3073` n `74` status `ready` deltaP `6.0764` edge `75.7351` maxDD `0.0`
- `market_context_high->unknown_4h` score `22.9697` n `135` status `ready` deltaP `4.7662` edge `1.8913` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.3563` n `61` status `ready` deltaP `24.4251` edge `0.7716` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.1422` n `61` status `ready` deltaP `33.4899` edge `0.6137` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.5981` n `61` status `ready` deltaP `16.5556` edge `0.599` maxDD `-9.7624`
- `news_risk_high->unknown_1h` score `4.2361` n `74` status `ready` deltaP `-3.3581` edge `0.403` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.0294` n `61` status `ready` deltaP `36.9251` edge `0.0468` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.7635` n `61` status `ready` deltaP `17.5774` edge `0.1238` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7609` n `135` status `ready` deltaP `18.9363` edge `0.1288` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.4038` n `74` status `ready` deltaP `26.7267` edge `-0.0201` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.95` n `74` status `ready` deltaP `18.6429` edge `-0.0019` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.9048` n `74` status `ready` deltaP `19.265` edge `0.0049` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7479` n `74` status `ready` deltaP `12.9066` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.7104` n `135` status `ready` deltaP `15.69` edge `0.0171` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5691` n `135` status `ready` deltaP `11.984` edge `0.0142` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5205` n `147` status `ready` deltaP `14.6106` edge `0.008` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.1555` n `147` status `ready` deltaP `12.3671` edge `0.0021` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0371` n `74` status `ready` deltaP `4.6731` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.1063` n `135` status `ready` deltaP `6.4702` edge `0.076` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.2072` n `61` status `ready` deltaP `5.8145` edge `0.0061` maxDD `-1.0474`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
