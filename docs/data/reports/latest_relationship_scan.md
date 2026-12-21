# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T04:52:27.787969+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9132`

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

- `market_context_high->commodity_24h` score `0.2207` n `80` status `ready` deltaP `17.282` edge `-0.0162` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0393` n `103` status `ready` deltaP `12.3642` edge `0.0218` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2491` n `103` status `ready` deltaP `1.1569` edge `0.0063` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6391` n `103` status `ready` deltaP `-1.0072` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6424` n `103` status `ready` deltaP `-0.5625` edge `-0.0033` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.84` n `103` status `ready` deltaP `3.3427` edge `-0.0027` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0939` n `80` status `ready` deltaP `-2.1179` edge `0.0141` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3748` n `103` status `ready` deltaP `-5.8519` edge `-0.0115` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4575` n `103` status `ready` deltaP `-11.3726` edge `-0.0073` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5354` n `103` status `ready` deltaP `-10.5706` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6677` n `103` status `ready` deltaP `-3.0987` edge `-0.0633` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.6968` n `103` status `ready` deltaP `-3.6975` edge `-0.0695` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-2.7866` n `80` status `ready` deltaP `-4.1731` edge `-0.0336` maxDD `-2.6635`
- `market_context_high->index_24h` score `-2.9953` n `80` status `ready` deltaP `-25.5311` edge `-0.0617` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.3838` n `103` status `ready` deltaP `-14.6852` edge `-0.0723` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.6117` n `103` status `ready` deltaP `-17.5392` edge `-0.1414` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.9925` n `103` status `ready` deltaP `-4.9593` edge `-0.1711` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-5.8784` n `103` status `ready` deltaP `0.3724` edge `-0.1505` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.724` n `80` status `ready` deltaP `-38.1304` edge `-1.0767` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-15.4903` n `80` status `ready` deltaP `-17.8411` edge `-1.0415` maxDD `-55.0401`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
