# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T20:07:31.874273+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `12668`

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

- `news_risk_high->unknown_1h` score `25.2492` n `39` status `ready` deltaP `-4.2146` edge `2.1598` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.3325` n `39` status `ready` deltaP `26.8684` edge `0.2399` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `2.9667` n `39` status `ready` deltaP `18.7735` edge `0.1945` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8107` n `39` status `ready` deltaP `26.1062` edge `0.0065` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.7664` n `39` status `ready` deltaP `22.0294` edge `0.0366` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8316` n `39` status `ready` deltaP `13.523` edge `0.0005` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.582` n `39` status `ready` deltaP `10.79` edge `0.0531` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4986` n `39` status `ready` deltaP `11.2583` edge `0.0517` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.4513` n `39` status `ready` deltaP `17.4289` edge `-0.0004` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.4098` n `140` status `ready` deltaP `12.3818` edge `0.0594` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.3408` n `39` status `ready` deltaP `10.3217` edge `0.0007` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.3676` n `140` status `ready` deltaP `3.9992` edge `0.0049` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4102` n `140` status `ready` deltaP `2.8443` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5311` n `140` status `ready` deltaP `1.3473` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5796` n `140` status `ready` deltaP `8.6411` edge `-0.001` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.6503` n `140` status `ready` deltaP `6.41` edge `0.026` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9184` n `140` status `ready` deltaP `-2.7527` edge `0.0083` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0142` n `140` status `ready` deltaP `-2.0531` edge `-0.0098` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.1143` n `140` status `ready` deltaP `-2.3737` edge `0.0063` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4395` n `39` status `ready` deltaP `-9.0128` edge `-0.0057` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
