# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T23:22:24.487276+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->unknown_4h` score `24.6847` n `100` status `ready` deltaP `1.3537` edge `2.0547` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.6192` n `82` status `ready` deltaP `29.1582` edge `0.0397` maxDD `-0.599`
- `market_context_high->equity_24h` score `2.2103` n `82` status `ready` deltaP `12.6228` edge `0.1197` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5831` n `82` status `ready` deltaP `10.0187` edge `0.0345` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2684` n `112` status `ready` deltaP `9.383` edge `0.0002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.2063` n `82` status `ready` deltaP `9.7264` edge `0.012` maxDD `-2.2635`
- `market_context_high->commodity_1h` score `-0.5368` n `112` status `ready` deltaP `-1.497` edge `-0.0027` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.5401` n `100` status `ready` deltaP `1.2683` edge `-0.0067` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.627` n `112` status `ready` deltaP `-3.8815` edge `-0.0033` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.0252` n `112` status `ready` deltaP `-2.4112` edge `-0.0223` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-1.1969` n `112` status `ready` deltaP `-4.7583` edge `-0.0053` maxDD `-1.0176`
- `market_context_high->metal_4h` score `-1.2062` n `100` status `ready` deltaP `-3.7134` edge `0.0013` maxDD `-0.8313`
- `market_context_high->equity_4h` score `-1.2598` n `100` status `ready` deltaP `-2.6768` edge `0.06` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.6606` n `82` status `ready` deltaP `0.0508` edge `-0.1085` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6896` n `100` status `ready` deltaP `-16.0854` edge `0.0252` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7934` n `112` status `ready` deltaP `-6.8541` edge `0.0146` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8792` n `100` status `ready` deltaP `-10.7439` edge `0.0055` maxDD `-0.984`
- `market_context_high->crypto_major_4h` score `-1.916` n `100` status `ready` deltaP `6.5366` edge `0.1879` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-2.9294` n `112` status `ready` deltaP `-9.661` edge `-0.0548` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.095` n `100` status `ready` deltaP `-8.5793` edge `-0.1813` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
