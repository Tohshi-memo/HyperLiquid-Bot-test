# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T07:52:28.990681+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9168`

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

- `market_context_high->commodity_4h` score `0.0405` n `103` status `ready` deltaP `12.2883` edge `0.0224` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1993` n `103` status `ready` deltaP `1.9054` edge `0.0077` maxDD `-0.3427`
- `market_context_high->commodity_24h` score `-0.3659` n `92` status `ready` deltaP `11.0573` edge `-0.04` maxDD `-1.45`
- `market_context_high->metal_1h` score `-0.6143` n `103` status `ready` deltaP `-0.1134` edge `-0.0027` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6631` n `103` status `ready` deltaP `-1.3066` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7604` n `103` status `ready` deltaP `4.6339` edge `-0.0011` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.8146` n `92` status `ready` deltaP `2.1683` edge `0.0088` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.4151` n `103` status `ready` deltaP `-6.0857` edge `-0.0151` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.498` n `103` status `ready` deltaP `-11.9109` edge `-0.0089` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5605` n `103` status `ready` deltaP `-10.87` edge `-0.0067` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6178` n `103` status `ready` deltaP `-2.4999` edge `-0.0609` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.7339` n `103` status `ready` deltaP `-4.1466` edge `-0.0696` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.4568` n `103` status `ready` deltaP `-15.4337` edge `-0.0734` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.7544` n `103` status `ready` deltaP `-17.9286` edge `-0.1571` maxDD `-8.3768`
- `market_context_high->fx_24h` score `-3.9481` n `92` status `ready` deltaP `-7.481` edge `-0.0404` maxDD `-4.0985`
- `market_context_high->index_24h` score `-4.0589` n `92` status `ready` deltaP `-18.7993` edge `-0.0608` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.129` n `103` status `ready` deltaP `-5.9496` edge `-0.182` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.0739` n `103` status `ready` deltaP `-0.3167` edge `-0.1622` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-18.2965` n `92` status `ready` deltaP `-21.7541` edge `-1.1835` maxDD `-66.3745`
- `market_context_high->equity_24h` score `-21.4556` n `92` status `ready` deltaP `-30.7464` edge `-1.0262` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
