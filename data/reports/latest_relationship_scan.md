# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T02:37:31.679446+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12183`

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

- `news_risk_high->unknown_24h` score `774.7236` n `74` status `ready` deltaP `2.4306` edge `64.5441` maxDD `0.0`
- `market_context_high->unknown_24h` score `301.4014` n `92` status `ready` deltaP `1.3436` edge `25.1122` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `266.6738` n `46` status `ready` deltaP `11.4329` edge `22.1466` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `266.6738` n `46` status `ready` deltaP `11.4329` edge `22.1466` maxDD `0.0`
- `market_context_high->unknown_4h` score `116.3532` n `172` status `ready` deltaP `6.2003` edge `9.6637` maxDD `-0.3812`
- `market_context_high->equity_24h` score `3.6049` n `92` status `ready` deltaP `22.3128` edge `0.4226` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.3038` n `74` status `ready` deltaP `-3.9569` edge `0.3293` maxDD `-1.2083`
- `market_context_high->index_24h` score `1.1474` n `92` status `ready` deltaP `28.1627` edge `0.0332` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.0682` n `74` status `ready` deltaP `19.1002` edge `0.0049` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7816` n `74` status `ready` deltaP `22.0392` edge `-0.0407` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6317` n `74` status `ready` deltaP `11.5593` edge `0.0014` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5579` n `74` status `ready` deltaP `15.454` edge `0.0014` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.49` n `46` status `ready` deltaP `16.6291` edge `0.0054` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.49` n `46` status `ready` deltaP `16.6291` edge `0.0054` maxDD `-0.2748`
- `market_context_high->metal_24h` score `0.4805` n `92` status `ready` deltaP `9.2014` edge `0.0527` maxDD `-2.587`
- `news_risk_high->metal_1h` score `0.1376` n `74` status `ready` deltaP `6.1701` edge `0.0001` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.0671` n `172` status `ready` deltaP `9.0648` edge `0.0086` maxDD `-1.2105`
- `risk_on_high->fx_1h` score `-0.1413` n `58` status `ready` deltaP `4.1968` edge `0.0013` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1413` n `58` status `ready` deltaP `4.1968` edge `0.0013` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.1516` n `184` status `ready` deltaP `7.8528` edge `-0.0002` maxDD `-0.7271`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
