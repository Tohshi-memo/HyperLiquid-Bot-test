# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T08:23:00.401530+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8784`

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

- `market_context_high->commodity_4h` score `0.0744` n `103` status `ready` deltaP `12.5932` edge `0.0232` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2086` n `103` status `ready` deltaP `1.7557` edge `0.0075` maxDD `-0.3427`
- `market_context_high->commodity_24h` score `-0.4746` n `94` status `ready` deltaP `9.7159` edge `-0.045` maxDD `-1.45`
- `market_context_high->metal_1h` score `-0.6167` n `103` status `ready` deltaP `-0.1134` edge `-0.003` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6631` n `103` status `ready` deltaP `-1.3066` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.743` n `103` status `ready` deltaP `4.9387` edge `-0.0009` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.957` n `94` status `ready` deltaP `0.9426` edge `0.0051` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.4182` n `103` status `ready` deltaP `-6.0857` edge `-0.0155` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5154` n `103` status `ready` deltaP `-12.2158` edge `-0.0091` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5354` n `103` status `ready` deltaP `-10.5706` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6171` n `103` status `ready` deltaP `-2.4999` edge `-0.0608` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7255` n `103` status `ready` deltaP `-4.1466` edge `-0.0689` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4425` n `103` status `ready` deltaP `-15.284` edge `-0.0732` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.7905` n `103` status `ready` deltaP `-18.2335` edge `-0.1597` maxDD `-8.3768`
- `market_context_high->index_24h` score `-3.989` n `94` status `ready` deltaP `-17.8959` edge `-0.061` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.1314` n `103` status `ready` deltaP `-5.9496` edge `-0.1823` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.1521` n `94` status `ready` deltaP `-7.8988` edge `-0.0422` maxDD `-4.4251`
- `market_context_high->crypto_major_4h` score `-6.1161` n `103` status `ready` deltaP `-0.4691` edge `-0.1647` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-18.9431` n `94` status `ready` deltaP `-22.3092` edge `-1.2178` maxDD `-69.2993`
- `market_context_high->equity_24h` score `-21.2919` n `94` status `ready` deltaP `-29.7505` edge `-1.0192` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
