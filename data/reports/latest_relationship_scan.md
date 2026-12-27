# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T17:22:35.118872+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13065`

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

- `news_risk_high->unknown_24h` score `905.0795` n `74` status `ready` deltaP `5.7292` edge `75.3851` maxDD `0.0`
- `market_context_high->unknown_4h` score `25.0417` n `138` status `ready` deltaP `4.9112` edge `2.063` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `8.095` n `61` status `ready` deltaP `23.9043` edge `0.7533` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.1056` n `61` status `ready` deltaP `33.3163` edge `0.6118` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.4028` n `61` status `ready` deltaP `16.0348` edge `0.5862` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0294` n `61` status `ready` deltaP `36.9251` edge `0.0468` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.705` n `61` status `ready` deltaP `17.0566` edge `0.1224` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.6828` n `138` status `ready` deltaP `18.275` edge `0.1267` maxDD `-5.9976`
- `news_risk_high->unknown_1h` score `1.6537` n `74` status `ready` deltaP `-3.5078` edge `0.1888` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `1.3453` n `74` status `ready` deltaP `26.2059` edge `-0.0215` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.9488` n `74` status `ready` deltaP `18.6429` edge `-0.002` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.9426` n `74` status `ready` deltaP `19.7223` edge `0.005` maxDD `-0.3012`
- `market_context_high->metal_4h` score `0.7567` n `138` status `ready` deltaP `16.2536` edge `0.0172` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5815` n `138` status `ready` deltaP `12.1686` edge `0.014` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.4822` n `150` status `ready` deltaP `14.1617` edge `0.0078` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0878` n `150` status `ready` deltaP `11.5509` edge `0.0019` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0535` n `74` status `ready` deltaP `4.9725` edge `-0.0027` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.1976` n `138` status `ready` deltaP `5.7198` edge `0.0734` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.2095` n `61` status `ready` deltaP `5.8145` edge `0.0058` maxDD `-1.0474`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
