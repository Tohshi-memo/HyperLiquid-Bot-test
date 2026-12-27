# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T16:22:29.360320+00:00`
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

- `news_risk_high->unknown_24h` score `909.3589` n `74` status `ready` deltaP `6.0764` edge `75.7394` maxDD `0.0`
- `market_context_high->unknown_4h` score `25.8733` n `134` status `ready` deltaP `4.7165` edge `2.1336` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.4422` n `61` status `ready` deltaP `24.5987` edge `0.7776` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.1669` n `61` status `ready` deltaP `33.6635` edge `0.6146` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.6612` n `61` status `ready` deltaP `16.7292` edge `0.6031` maxDD `-9.7624`
- `news_risk_high->unknown_1h` score `4.2169` n `74` status `ready` deltaP `-3.5078` edge `0.4024` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.0445` n `61` status `ready` deltaP `37.0987` edge `0.0469` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.7845` n `61` status `ready` deltaP `17.751` edge `0.1244` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.7548` n `134` status `ready` deltaP `18.7704` edge `0.1294` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.4249` n `74` status `ready` deltaP `26.9003` edge `-0.0195` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.95` n `74` status `ready` deltaP `18.6429` edge `-0.0019` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8914` n `74` status `ready` deltaP `19.1125` edge `0.0048` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7479` n `74` status `ready` deltaP `12.9066` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.6937` n `134` status `ready` deltaP `15.4965` edge `0.017` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5958` n `134` status `ready` deltaP `12.3179` edge `0.0142` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5485` n `146` status `ready` deltaP `14.9455` edge `0.0081` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.177` n `146` status `ready` deltaP `12.6507` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0293` n `74` status `ready` deltaP `4.5234` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.077` n `134` status `ready` deltaP `6.7323` edge `0.0767` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.2064` n `61` status `ready` deltaP `5.8145` edge `0.0062` maxDD `-1.0474`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
