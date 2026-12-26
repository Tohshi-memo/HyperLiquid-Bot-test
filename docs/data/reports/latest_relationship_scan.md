# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T05:22:30.433517+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11941`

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

- `news_risk_high->unknown_1h` score `5.3114` n `58` status `ready` deltaP `0.4233` edge `0.4674` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `1.1606` n `58` status `ready` deltaP `17.9899` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.8991` n `53` status `ready` deltaP `25.3193` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.8085` n `58` status `ready` deltaP `8.9201` edge `0.0599` maxDD `-1.4929`
- `news_risk_high->crypto_alt_4h` score `0.7688` n `53` status `ready` deltaP `14.7607` edge `0.1112` maxDD `-6.5496`
- `news_risk_high->metal_4h` score `0.2532` n `53` status `ready` deltaP `11.407` edge `-0.0017` maxDD `-0.3506`
- `market_context_high->metal_24h` score `0.1969` n `139` status `ready` deltaP `10.1094` edge `0.0568` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1163` n `58` status `ready` deltaP `6.2255` edge `-0.003` maxDD `-0.221`
- `news_risk_high->commodity_4h` score `-0.2523` n `53` status `ready` deltaP `4.9442` edge `0.0103` maxDD `-1.0485`
- `market_context_high->metal_1h` score `-0.3011` n `139` status `ready` deltaP `5.1588` edge `0.0057` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4203` n `139` status `ready` deltaP `2.6343` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4329` n `139` status `ready` deltaP `10.1569` edge `0.0289` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5502` n `139` status `ready` deltaP `1.1082` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5764` n `139` status `ready` deltaP `8.8535` edge `-0.002` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.857` n `139` status `ready` deltaP `-1.6462` edge `0.0088` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.948` n `139` status `ready` deltaP `0.4935` edge `0.0085` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.9596` n `58` status `ready` deltaP `0.0774` edge `-0.0269` maxDD `-5.0651`
- `market_context_high->commodity_1h` score `-1.0551` n `139` status `ready` deltaP `-2.7636` edge `-0.0103` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2279` n `58` status `ready` deltaP `-10.7991` edge `-0.0028` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.3961` n `139` status `ready` deltaP `6.0152` edge `0.3106` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
