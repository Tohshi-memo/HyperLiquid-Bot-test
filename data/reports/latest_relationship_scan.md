# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T19:37:28.741017+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10529`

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

- `market_context_high->metal_24h` score `0.128` n `127` status `ready` deltaP `9.5636` edge `0.0547` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2337` n `140` status `ready` deltaP `6.2447` edge `0.0071` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4709` n `140` status `ready` deltaP `1.7964` edge `0.0` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6066` n `140` status `ready` deltaP `8.0314` edge `-0.0004` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6739` n `140` status `ready` deltaP `4.7909` edge `0.015` maxDD `-2.3332`
- `market_context_high->fx_1h` score `-0.6904` n `140` status `ready` deltaP `-0.5988` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0438` n `140` status `ready` deltaP `-2.6519` edge `-0.0096` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1018` n `140` status `ready` deltaP `-5.649` edge `0.0041` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5836` n `127` status `ready` deltaP `-6.2719` edge `-0.0091` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8886` n `140` status `ready` deltaP `-2.8484` edge `-0.0041` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4114` n `140` status `ready` deltaP `-8.4582` edge `0.0045` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6608` n `140` status `ready` deltaP `-3.4902` edge `-0.0171` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8394` n `140` status `ready` deltaP `5.7796` edge `-0.0952` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2577` n `140` status `ready` deltaP `3.8197` edge `-0.0917` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.6758` n `127` status `ready` deltaP `-1.5406` edge `-0.0981` maxDD `-19.0312`
- `market_context_high->fx_24h` score `-4.011` n `127` status `ready` deltaP `-2.2966` edge `-0.0171` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5294` n `140` status `ready` deltaP `-5.3807` edge `-0.0748` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.219` n `140` status `ready` deltaP `-4.769` edge `-0.0882` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.4607` n `127` status `ready` deltaP `-6.3894` edge `-0.1278` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.6521` n `127` status `ready` deltaP `-20.7485` edge `-1.1529` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
