# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T21:52:53.500995+00:00`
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

- `news_risk_high->unknown_24h` score `842.5917` n `74` status `ready` deltaP `2.9514` edge `70.1963` maxDD `0.0`
- `market_context_high->unknown_4h` score `148.6263` n `156` status `ready` deltaP `5.6637` edge `12.3567` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `51.8217` n `76` status `ready` deltaP `-0.996` edge `4.3401` maxDD `-0.5323`
- `news_risk_high->unknown_1h` score `6.9458` n `74` status `ready` deltaP `-3.8072` edge `0.6318` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.4061` n `76` status `ready` deltaP `33.4978` edge `0.5523` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `3.8982` n `76` status `ready` deltaP `17.8089` edge `0.4442` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `3.2625` n `76` status `ready` deltaP `16.621` edge `0.3206` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0957` n `76` status `ready` deltaP `38.2036` edge `0.0438` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.5455` n `76` status `ready` deltaP `18.1378` edge `0.1019` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.1179` n `156` status `ready` deltaP `13.8993` edge `0.1088` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.9645` n `74` status `ready` deltaP `23.0809` edge `-0.0324` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9192` n `74` status `ready` deltaP `18.0331` edge `-0.0004` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8899` n `156` status `ready` deltaP `17.2882` edge `0.0214` maxDD `-2.3332`
- `news_risk_high->fx_4h` score `0.7819` n `74` status `ready` deltaP `17.893` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6736` n `74` status `ready` deltaP `12.0084` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5329` n `156` status `ready` deltaP `11.7261` edge `0.0129` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.3928` n `168` status `ready` deltaP `13.2093` edge `0.0067` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0574` n `168` status `ready` deltaP `11.1563` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0535` n `74` status `ready` deltaP `4.9725` edge `-0.0027` maxDD `-0.221`
- `risk_on_high->metal_1h` score `0.0195` n `39` status `ready` deltaP `5.7002` edge `-0.0015` maxDD `-0.3872`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
