# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T11:52:30.890100+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8410`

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

- `market_context_high->commodity_1h` score `-0.2` n `100` status `ready` deltaP `1.9521` edge `0.0073` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3622` n `92` status `ready` deltaP `5.627` edge `0.017` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5806` n `100` status `ready` deltaP `-0.2994` edge `-0.0037` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.9175` n `92` status `ready` deltaP `1.9287` edge `-0.0032` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.2938` n `92` status `ready` deltaP `-8.9607` edge `-0.0042` maxDD `-0.4881`
- `market_context_high->crypto_alt_1h` score `-1.3601` n `100` status `ready` deltaP `-2.1497` edge `-0.0577` maxDD `-4.8541`
- `market_context_high->index_1h` score `-1.6184` n `100` status `ready` deltaP `-11.6467` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.342` n `92` status `ready` deltaP `-9.153` edge `-0.0084` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.544` n `100` status `ready` deltaP `-2.7485` edge `-0.0631` maxDD `-7.1131`
- `market_context_high->equity_4h` score `-3.1958` n `92` status `ready` deltaP `-16.5496` edge `-0.108` maxDD `-7.3108`
- `market_context_high->equity_1h` score `-3.2741` n `100` status `ready` deltaP `-14.7425` edge `-0.066` maxDD `-3.3514`
- `market_context_high->crypto_alt_4h` score `-3.8587` n `92` status `ready` deltaP `-4.7853` edge `-0.1962` maxDD `-15.328`
- `market_context_high->crypto_major_4h` score `-7.0101` n `92` status `ready` deltaP `-3.0488` edge `-0.222` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-58.709` n `100` status `ready` deltaP `4.7066` edge `-4.9109` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-171.291` n `92` status `ready` deltaP `-14.316` edge `-14.1046` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `498.7589` n `29` status `thin_sample` deltaP `11.3961` edge `42.9277` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `113.4242` n `13` status `thin_sample` deltaP `5.5556` edge `21.7753` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.5694` n `29` status `thin_sample` deltaP `1.0169` edge `1.1801` maxDD `-0.7014`
- `market_context_high->equity_24h` score `10.0311` n `13` status `thin_sample` deltaP `34.375` edge `1.6999` maxDD `0.0`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
