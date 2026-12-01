# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T22:22:36.549134+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7704`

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

- `market_context_high->unknown_4h` score `161.7512` n `116` status `ready` deltaP `0.41` edge `13.4832` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.901` n `112` status `ready` deltaP `29.3899` edge `0.2215` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3382` n `116` status `ready` deltaP `10.5307` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1782` n `116` status `ready` deltaP `7.3118` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3167` n `112` status `ready` deltaP `16.8154` edge `0.027` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6132` n `116` status `ready` deltaP `-2.3952` edge `-0.0065` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6338` n `116` status `ready` deltaP `-3.8922` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8798` n `116` status `ready` deltaP `-5.6215` edge `-0.0126` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9778` n `116` status `ready` deltaP `9.5931` edge `0.2878` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1887` n `112` status `ready` deltaP `-2.0337` edge `-0.0328` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.1952` n `116` status `ready` deltaP `-2.4262` edge `-0.044` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5118` n `116` status `ready` deltaP `-11.0019` edge `0.0141` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.585` n `116` status `ready` deltaP `-4.4962` edge `0.0256` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9962` n `116` status `ready` deltaP `-11.7325` edge `-0.0029` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3135` n `116` status `ready` deltaP `-3.874` edge `-0.0671` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4352` n `116` status `ready` deltaP `-11.0597` edge `-0.036` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8182` n `116` status `ready` deltaP `-8.884` edge `-0.0466` maxDD `-16.7721`
- `market_context_high->equity_24h` score `-6.1255` n `112` status `ready` deltaP `0.5704` edge `-0.4946` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-6.1326` n `112` status `ready` deltaP `-8.7054` edge `-0.2698` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0209` n `116` status `ready` deltaP `-5.2249` edge `-0.0687` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
