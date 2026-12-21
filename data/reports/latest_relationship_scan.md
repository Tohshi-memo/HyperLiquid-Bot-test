# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T09:22:33.764735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8920`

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

- `market_context_high->commodity_4h` score `0.1046` n `103` status `ready` deltaP `12.7457` edge `0.0247` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1977` n `103` status `ready` deltaP `1.9054` edge `0.0079` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6198` n `103` status `ready` deltaP `-0.1134` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6367` n `103` status `ready` deltaP `-1.0072` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7256` n `103` status `ready` deltaP `5.2436` edge `-0.0007` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-0.7412` n `98` status `ready` deltaP `7.1975` edge `-0.0564` maxDD `-1.9288`
- `market_context_high->metal_24h` score `-1.2005` n `98` status `ready` deltaP `-1.1861` edge `-0.001` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.4025` n `103` status `ready` deltaP `-5.9333` edge `-0.0145` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.5423` n `103` status `ready` deltaP `-12.6731` edge `-0.0095` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5737` n `103` status `ready` deltaP `-11.0197` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6147` n `103` status `ready` deltaP `-2.4999` edge `-0.0605` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7111` n `103` status `ready` deltaP `-4.1466` edge `-0.0677` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.464` n `103` status `ready` deltaP `-15.4337` edge `-0.074` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.8511` n `103` status `ready` deltaP `-18.8432` edge `-0.1634` maxDD `-8.3768`
- `market_context_high->index_24h` score `-3.8579` n `98` status `ready` deltaP `-16.2419` edge `-0.0611` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.1243` n `103` status `ready` deltaP `-5.9496` edge `-0.1814` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.5217` n `98` status `ready` deltaP `-8.6408` edge `-0.0443` maxDD `-4.992`
- `market_context_high->crypto_major_4h` score `-6.1233` n `103` status `ready` deltaP `-0.4691` edge `-0.1653` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-20.6501` n `98` status `ready` deltaP `-23.3513` edge `-1.3063` maxDD `-77.8383`
- `market_context_high->equity_24h` score `-20.9813` n `98` status `ready` deltaP `-27.9229` edge `-1.0055` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
