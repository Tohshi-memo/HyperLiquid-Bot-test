# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T07:07:24.857467+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8576`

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

- `market_context_high->equity_24h` score `4.3093` n `37` status `ready` deltaP `11.3645` edge `0.3024` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4652` n `37` status `ready` deltaP `28.9696` edge `0.0212` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7895` n `72` status `ready` deltaP `12.9491` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1984` n `72` status `ready` deltaP `7.2493` edge `0.0078` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1468` n `72` status `ready` deltaP `6.1959` edge `0.0032` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.088` n `72` status `ready` deltaP `2.3287` edge `0.0078` maxDD `-0.4347`
- `market_context_high->commodity_24h` score `-0.2921` n `37` status `ready` deltaP `25.3519` edge `-0.0508` maxDD `-10.1198`
- `market_context_high->equity_1h` score `-0.4198` n `72` status `ready` deltaP `3.2435` edge `-0.0152` maxDD `-2.1532`
- `market_context_high->index_24h` score `-0.5067` n `37` status `ready` deltaP `-1.0088` edge `0.0172` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.5088` n `72` status `ready` deltaP `-1.7964` edge `-0.0039` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6114` n `72` status `ready` deltaP `2.185` edge `0.0067` maxDD `-0.4441`
- `market_context_high->fx_24h` score `-0.8783` n `37` status `ready` deltaP `-2.6887` edge `-0.0149` maxDD `-0.8958`
- `market_context_high->crypto_major_1h` score `-1.3382` n `72` status `ready` deltaP `-5.2146` edge `-0.0093` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2241` n `72` status `ready` deltaP `-19.3259` edge `0.0015` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7538` n `72` status `ready` deltaP `-17.5474` edge `-0.1606` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1854` n `72` status `ready` deltaP `-22.7981` edge `-0.022` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.439` n `72` status `ready` deltaP `-9.506` edge `-0.1112` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.1137` n `72` status `ready` deltaP `-8.8754` edge `-0.2498` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.7534` n `37` status `ready` deltaP `-33.1644` edge `-0.6782` maxDD `-36.4125`
- `market_context_high->crypto_alt_4h` score `-18.9868` n `72` status `ready` deltaP `-29.8442` edge `-0.6238` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
