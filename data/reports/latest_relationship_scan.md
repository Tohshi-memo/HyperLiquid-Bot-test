# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T16:52:32.053353+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8365`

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

- `market_context_high->metal_24h` score `0.2472` n `103` status `ready` deltaP `8.33` edge `0.0562` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4518` n `112` status `ready` deltaP `1.3473` edge `-0.0031` maxDD `-0.4825`
- `market_context_high->commodity_1h` score `-0.5865` n `112` status `ready` deltaP `-3.1384` edge `-0.0062` maxDD `-0.512`
- `market_context_high->metal_4h` score `-0.8147` n `109` status `ready` deltaP `2.7453` edge `0.003` maxDD `-1.7265`
- `market_context_high->metal_1h` score `-0.9715` n `112` status `ready` deltaP `0.0` edge `-0.0047` maxDD `-0.7673`
- `market_context_high->commodity_4h` score `-1.0229` n `109` status `ready` deltaP `4.9214` edge `-0.0171` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-1.1945` n `109` status `ready` deltaP `4.1313` edge `0.0002` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.2204` n `112` status `ready` deltaP `-6.6938` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.342` n `109` status `ready` deltaP `-9.4666` edge `-0.0052` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.0436` n `112` status `ready` deltaP `-4.908` edge `-0.0789` maxDD `-8.0309`
- `market_context_high->commodity_24h` score `-2.4854` n `103` status `ready` deltaP `-6.4017` edge `-0.1761` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0156` n `109` status `ready` deltaP `-13.7489` edge `-0.0981` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.4756` n `112` status `ready` deltaP `-13.4142` edge `-0.0698` maxDD `-5.0988`
- `market_context_high->fx_24h` score `-3.6234` n `103` status `ready` deltaP `1.4832` edge `-0.0093` maxDD `-5.5361`
- `market_context_high->crypto_major_1h` score `-3.8177` n `112` status `ready` deltaP `-7.8914` edge `-0.0909` maxDD `-8.6372`
- `market_context_high->crypto_alt_4h` score `-3.9328` n `109` status `ready` deltaP `-2.446` edge `-0.1802` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3604` n `103` status `ready` deltaP `-20.4828` edge `-0.0747` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9055` n `109` status `ready` deltaP `1.3845` edge `-0.1595` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.5254` n `103` status `ready` deltaP `-24.8871` edge `-0.8431` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.413` n `103` status `ready` deltaP `-20.2754` edge `-1.2526` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
