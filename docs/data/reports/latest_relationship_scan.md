# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T19:22:26.889802+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9100`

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

- `market_context_high->equity_24h` score `4.8488` n `72` status `ready` deltaP `17.0139` edge `0.3103` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.8168` n `72` status `ready` deltaP `14.4097` edge `0.0247` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4858` n `72` status `ready` deltaP `14.0625` edge `0.0089` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2704` n `87` status `ready` deltaP `8.3695` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1414` n `87` status `ready` deltaP `6.6267` edge `0.0072` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0464` n `72` status `ready` deltaP `26.0417` edge `-0.0239` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.4073` n `87` status `ready` deltaP `-1.7723` edge `0.0067` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.4252` n `87` status `ready` deltaP `0.425` edge `-0.0015` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.5517` n `72` status `ready` deltaP `6.0764` edge `-0.0065` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.6649` n `87` status `ready` deltaP `-4.2209` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7047` n `87` status `ready` deltaP `1.3492` edge `0.0059` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1399` n `87` status `ready` deltaP `-2.0665` edge `-0.0393` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.186` n `87` status `ready` deltaP `-14.2732` edge `-0.0103` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3935` n `87` status `ready` deltaP `-7.6691` edge `-0.0569` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4722` n `87` status `ready` deltaP `-23.9627` edge `0.0006` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-4.0165` n `87` status `ready` deltaP `-9.0657` edge `-0.0706` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.3186` n `87` status `ready` deltaP `-2.828` edge `-0.0577` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.7226` n `87` status `ready` deltaP `-11.9726` edge `-0.1407` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.0297` n `87` status `ready` deltaP `-21.2065` edge `-0.3951` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-17.178` n `72` status `ready` deltaP `-22.9167` edge `-0.2614` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
