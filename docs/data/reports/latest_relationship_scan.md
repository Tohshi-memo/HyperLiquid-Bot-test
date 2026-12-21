# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T01:55:14.926688+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9274`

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

- `market_context_high->commodity_24h` score `0.0518` n `68` status `ready` deltaP `13.8398` edge `-0.005` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0017` n `101` status `ready` deltaP `12.071` edge `0.0207` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.26` n `103` status `ready` deltaP `0.9331` edge `0.0064` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6166` n `103` status `ready` deltaP `-0.1872` edge `-0.0025` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7504` n `103` status `ready` deltaP `-2.2784` edge `-0.0043` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8785` n `101` status `ready` deltaP `2.7834` edge `-0.0039` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3889` n `101` status `ready` deltaP `-10.3184` edge `-0.0058` maxDD `-0.6114`
- `market_context_high->index_1h` score `-1.4575` n `103` status `ready` deltaP `-9.7465` edge `-0.0056` maxDD `-0.4036`
- `market_context_high->fx_24h` score `-1.4803` n `68` status `ready` deltaP `1.2064` edge `-0.0252` maxDD `-1.4962`
- `market_context_high->metal_24h` score `-1.5131` n `68` status `ready` deltaP `-8.6482` edge `0.0227` maxDD `-2.2908`
- `market_context_high->crypto_alt_1h` score `-1.6413` n `103` status `ready` deltaP `-2.576` edge `-0.0634` maxDD `-6.388`
- `market_context_high->metal_4h` score `-2.1856` n `101` status `ready` deltaP `-6.4333` edge `-0.0135` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.7039` n `103` status `ready` deltaP `-3.7718` edge `-0.0696` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.1735` n `103` status `ready` deltaP `-13.5574` edge `-0.0623` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.2562` n `68` status `ready` deltaP `-31.4767` edge `-0.056` maxDD `-1.4628`
- `market_context_high->equity_4h` score `-3.5212` n `101` status `ready` deltaP `-17.7042` edge `-0.1287` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.9419` n `101` status `ready` deltaP `-4.8359` edge `-0.1704` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9032` n `101` status `ready` deltaP `0.4973` edge `-0.1534` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-12.3996` n `68` status `ready` deltaP `-12.547` edge `-0.8844` maxDD `-42.7319`
- `market_context_high->equity_24h` score `-14.8072` n `68` status `ready` deltaP `-44.9584` edge `-1.059` maxDD `-24.8372`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
