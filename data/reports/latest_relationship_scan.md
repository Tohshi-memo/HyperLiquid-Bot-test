# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T16:22:49.471725+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8128`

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

- `market_context_high->unknown_4h` score `281.4362` n `116` status `ready` deltaP `0.8674` edge `23.4539` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6187` n `116` status `ready` deltaP `30.1066` edge `0.1932` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3398` n `116` status `ready` deltaP `10.5307` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0721` n `116` status `ready` deltaP `9.2935` edge `-0.0002` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2518` n `116` status `ready` deltaP `17.3133` edge `0.032` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6474` n `116` status `ready` deltaP `-3.1437` edge `-0.0059` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.7118` n `116` status `ready` deltaP `0.0719` edge `-0.0071` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.7366` n `116` status `ready` deltaP `-5.3892` edge `-0.0073` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.7573` n `116` status `ready` deltaP `9.2883` edge `0.3181` maxDD `-24.836`
- `market_context_high->metal_1h` score `-1.0894` n `116` status `ready` deltaP `-8.1664` edge `-0.0225` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.5577` n `116` status `ready` deltaP `-4.522` edge `-0.0765` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5739` n `116` status `ready` deltaP `-12.5263` edge `0.0163` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.652` n `116` status `ready` deltaP `-4.7956` edge `0.019` maxDD `-13.2394`
- `market_context_high->equity_24h` score `-1.8296` n `116` status `ready` deltaP `4.0649` edge `-0.1599` maxDD `-0.2397`
- `market_context_high->index_4h` score `-2.1518` n `116` status `ready` deltaP `-14.1716` edge `-0.0066` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.5984` n `116` status `ready` deltaP `-5.0935` edge `-0.0955` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8852` n `116` status `ready` deltaP `-9.6325` edge `-0.0502` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0758` n `116` status `ready` deltaP `-15.6329` edge `-0.0589` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4752` n `116` status `ready` deltaP `-0.0778` edge `-0.1892` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.638` n `116` status `ready` deltaP `-3.4961` edge `0.1896` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
