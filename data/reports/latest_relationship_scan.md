# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T07:52:33.756915+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11861`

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

- `news_risk_high->unknown_24h` score `919.2853` n `30` status `ready` deltaP `-1.8948` edge `76.6369` maxDD `-0.7064`
- `news_risk_high->commodity_24h` score `5.0379` n `30` status `ready` deltaP `45.7539` edge `0.1148` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.3853` n `30` status `ready` deltaP `30.9128` edge `0.0223` maxDD `-0.0352`
- `news_risk_high->fx_4h` score `1.2424` n `58` status `ready` deltaP `23.6052` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->metal_24h` score `1.2213` n `30` status `ready` deltaP `23.9804` edge `-0.0256` maxDD `-0.2664`
- `news_risk_high->unknown_1h` score `1.1742` n `60` status `ready` deltaP `0.6986` edge `0.1208` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `1.0918` n `60` status `ready` deltaP `17.1158` edge `0.0027` maxDD `-0.0655`
- `news_risk_high->crypto_alt_1h` score `0.4304` n `60` status `ready` deltaP `7.1158` edge `0.0483` maxDD `-2.1231`
- `news_risk_high->metal_1h` score `0.1903` n `60` status `ready` deltaP `7.6048` edge `-0.0027` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.0533` n `139` status `ready` deltaP `8.4648` edge `0.0558` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `0.0087` n `58` status `ready` deltaP `7.1747` edge `-0.0035` maxDD `-0.4576`
- `market_context_high->metal_1h` score `-0.3003` n `139` status `ready` deltaP `5.1588` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3606` n `58` status `ready` deltaP `10.6755` edge `0.0579` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.3962` n `139` status `ready` deltaP `3.0834` edge `0.001` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.573` n `139` status `ready` deltaP `0.8088` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5983` n `139` status `ready` deltaP `8.4611` edge `-0.0022` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.7279` n `58` status `ready` deltaP `2.2096` edge `0.0091` maxDD `-1.0925`
- `market_context_high->index_4h` score `-0.7795` n `139` status `ready` deltaP `-0.2004` edge `0.0091` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.8766` n `139` status `ready` deltaP `1.7914` edge `0.009` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
