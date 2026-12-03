# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T08:22:30.953120+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8726`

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

- `market_context_high->unknown_4h` score `290.1388` n `116` status `ready` deltaP `1.0198` edge `24.1781` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.2445` n `116` status `ready` deltaP `34.7941` edge `0.2141` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.5799` n `116` status `ready` deltaP `13.4041` edge `0.4621` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4262` n `116` status `ready` deltaP `12.0277` edge `0.0028` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.227` n `116` status `ready` deltaP `8.2316` edge `-0.0163` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.0977` n `116` status `ready` deltaP `22.1744` edge `0.0444` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0946` n `116` status `ready` deltaP `11.7325` edge `0.0049` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.2395` n `116` status `ready` deltaP `3.8913` edge `0.0068` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5586` n `116` status `ready` deltaP `-1.6467` edge `-0.0045` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6851` n `116` status `ready` deltaP `-4.7904` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9904` n `116` status `ready` deltaP `-7.1185` edge `-0.0168` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.1187` n `116` status `ready` deltaP `-2.4004` edge `0.0714` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3331` n `116` status `ready` deltaP `-4.2226` edge `-0.0497` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.3487` n `116` status `ready` deltaP `-9.0202` edge `0.0218` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1505` n `116` status `ready` deltaP `-14.4764` edge `-0.0044` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3684` n `116` status `ready` deltaP `-5.246` edge `-0.065` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.4533` n `116` status `ready` deltaP `-8.2852` edge `-0.0038` maxDD `-16.7721`
- `market_context_high->crypto_major_24h` score `-2.9298` n `116` status `ready` deltaP `7.4414` edge `0.5921` maxDD `-63.3858`
- `market_context_high->metal_4h` score `-2.9822` n `116` status `ready` deltaP `-15.6329` edge `-0.0511` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-5.0687` n `116` status `ready` deltaP `-1.4667` edge `-0.2294` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
