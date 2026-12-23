# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T22:07:35.224780+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10128`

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

- `market_context_high->metal_24h` score `-0.1966` n `108` status `ready` deltaP `5.7871` edge `0.044` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.2823` n `138` status `ready` deltaP `3.096` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.5169` n `138` status `ready` deltaP `2.2282` edge `0.0005` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7735` n `126` status `ready` deltaP `5.3087` edge `-0.0138` maxDD `-1.9944`
- `market_context_high->index_1h` score `-0.8078` n `138` status `ready` deltaP `-3.4974` edge `-0.0054` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.2236` n `126` status `ready` deltaP `-2.1341` edge `-0.0087` maxDD `-2.3824`
- `market_context_high->fx_4h` score `-1.3018` n `126` status `ready` deltaP `3.1432` edge `0.0019` maxDD `-0.8401`
- `market_context_high->commodity_1h` score `-2.0193` n `138` status `ready` deltaP `-6.7257` edge `-0.0164` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.0727` n `126` status `ready` deltaP `-9.4246` edge `-0.0022` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.2014` n `108` status `ready` deltaP `-14.5834` edge `-0.0329` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.6648` n `108` status `ready` deltaP `0.0` edge `-0.0856` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.5377` n `126` status `ready` deltaP `3.2109` edge `-0.1676` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.7632` n `138` status `ready` deltaP `-8.815` edge `-0.0584` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.01` n `108` status `ready` deltaP `-3.125` edge `-0.0189` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.7996` n `126` status `ready` deltaP `-13.4243` edge `-0.0524` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.2311` n `138` status `ready` deltaP `-8.4678` edge `-0.1127` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.3948` n `138` status `ready` deltaP `-10.2165` edge `-0.1419` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.5201` n `126` status `ready` deltaP `-1.0986` edge `-0.1846` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.6894` n `108` status `ready` deltaP `-15.3935` edge `-0.352` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-36.712` n `108` status `ready` deltaP `-25.7523` edge `-1.4792` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
