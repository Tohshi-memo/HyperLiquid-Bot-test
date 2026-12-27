# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T01:22:34.061926+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11803`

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

- `news_risk_high->unknown_24h` score `963.4237` n `46` status `ready` deltaP `6.5858` edge `80.2414` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.7821` n `74` status `ready` deltaP `-3.3581` edge `1.6985` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.3443` n `91` status `ready` deltaP `28.2858` edge `0.5944` maxDD `-17.009`
- `market_context_high->index_24h` score `2.4901` n `91` status `ready` deltaP `32.3233` edge `0.0492` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8353` n `91` status `ready` deltaP `21.8695` edge `0.1066` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `1.7919` n `46` status `ready` deltaP `23.3064` edge `0.0197` maxDD `-0.0602`
- `news_risk_high->metal_4h` score `1.2375` n `74` status `ready` deltaP `21.9965` edge `-0.0003` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `1.1254` n `46` status `ready` deltaP `24.2823` edge `-0.027` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `0.7817` n `46` status `ready` deltaP `18.077` edge `0.0679` maxDD `-1.7223`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6281` n `74` status `ready` deltaP `11.4096` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1063` n `125` status `ready` deltaP `8.4982` edge `0.0013` maxDD `-0.7271`
- `market_context_high->index_4h` score `-0.1704` n `113` status `ready` deltaP `4.8376` edge `0.0134` maxDD `-0.7333`
- `news_risk_high->crypto_alt_1h` score `-0.1807` n `74` status `ready` deltaP `6.2996` edge `0.0334` maxDD `-3.8849`
- `market_context_high->metal_4h` score `-0.3018` n `113` status `ready` deltaP `3.3766` edge `0.0138` maxDD `-2.3332`
- `news_risk_high->index_1h` score `-0.3177` n `74` status `ready` deltaP `-1.8045` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3548` n `125` status `ready` deltaP `3.3054` edge `0.007` maxDD `-0.9622`
- `market_context_high->equity_4h` score `-0.4586` n `113` status `ready` deltaP `4.7188` edge `0.1029` maxDD `-9.1193`
- `news_risk_high->crypto_major_1h` score `-0.6045` n `74` status `ready` deltaP `2.8565` edge `-0.0015` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
