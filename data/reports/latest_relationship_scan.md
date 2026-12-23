# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T23:52:37.437079+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10125`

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

- `market_context_high->metal_24h` score `-0.1639` n `108` status `ready` deltaP `5.7871` edge `0.0482` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3591` n `141` status `ready` deltaP `2.151` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4753` n `141` status `ready` deltaP `2.9239` edge `0.0012` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.6742` n `133` status `ready` deltaP `6.5743` edge `-0.0095` maxDD `-1.9944`
- `market_context_high->index_1h` score `-0.7376` n `141` status `ready` deltaP `-2.2221` edge `-0.0049` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0174` n `133` status `ready` deltaP `0.4975` edge `0.0002` maxDD `-2.3824`
- `market_context_high->fx_4h` score `-1.4821` n `133` status `ready` deltaP `0.9857` edge `0.0014` maxDD `-0.8518`
- `market_context_high->index_4h` score `-1.8216` n `133` status `ready` deltaP `-6.9308` edge `0.0021` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9218` n `141` status `ready` deltaP `-5.6111` edge `-0.0157` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.1819` n `108` status `ready` deltaP `-14.5834` edge `-0.0304` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.42` n `108` status `ready` deltaP `1.2153` edge `-0.0733` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.3273` n `133` status `ready` deltaP `3.6264` edge `-0.1434` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.6675` n `141` status `ready` deltaP `-8.053` edge `-0.0555` maxDD `-10.3815`
- `market_context_high->crypto_alt_4h` score `-3.9188` n `133` status `ready` deltaP `0.3759` edge `-0.1535` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.0184` n `108` status `ready` deltaP `-3.125` edge `-0.0196` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.1237` n `133` status `ready` deltaP `-10.375` edge `-0.0164` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-4.9658` n `141` status `ready` deltaP `-6.9658` edge `-0.1006` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.1222` n `141` status `ready` deltaP `-8.6837` edge `-0.1294` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-7.4827` n `108` status `ready` deltaP `-15.3935` edge `-0.3255` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-35.5828` n `108` status `ready` deltaP `-24.537` edge `-1.3932` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
