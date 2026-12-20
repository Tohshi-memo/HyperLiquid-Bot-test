# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T09:37:51.092067+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8095`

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

- `news_risk_high->unknown_4h` score `912.5029` n `38` status `ready` deltaP `10.398` edge `75.9798` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `33.7494` n `38` status `ready` deltaP `5.6177` edge `2.7921` maxDD `-0.7014`
- `news_risk_high->metal_1h` score `1.0444` n `38` status `ready` deltaP `15.7895` edge `0.0033` maxDD `-0.056`
- `news_risk_high->commodity_24h` score `0.9489` n `31` status `ready` deltaP `24.6135` edge `-0.0162` maxDD `-0.4321`
- `news_risk_high->crypto_major_4h` score `0.9413` n `38` status `ready` deltaP `15.8296` edge `0.008` maxDD `-1.4735`
- `news_risk_high->fx_4h` score `0.9408` n `38` status `ready` deltaP `22.5048` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8187` n `38` status `ready` deltaP `21.8549` edge `-0.0076` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.0297` n `38` status `ready` deltaP `4.6534` edge `0.0098` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `-0.1663` n `95` status `ready` deltaP `3.5392` edge `0.0085` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.2489` n `38` status `ready` deltaP `-0.2994` edge `0.0004` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.4524` n `83` status `ready` deltaP `3.5924` edge `0.019` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4531` n `95` status `ready` deltaP `1.2795` edge `-0.0036` maxDD `-0.415`
- `market_context_high->index_4h` score `-1.1123` n `83` status `ready` deltaP `-5.7559` edge `-0.0023` maxDD `-0.4881`
- `market_context_high->metal_1h` score `-1.161` n `95` status `ready` deltaP `-2.6316` edge `-0.0039` maxDD `-0.6911`
- `news_risk_high->index_4h` score `-1.3266` n `38` status `ready` deltaP `-18.5334` edge `-0.0152` maxDD `-0.1719`
- `news_risk_high->commodity_1h` score `-1.3426` n `38` status `ready` deltaP `-16.9871` edge `-0.0061` maxDD `-0.222`
- `market_context_high->index_1h` score `-1.4437` n `95` status `ready` deltaP `-9.5414` edge `-0.0062` maxDD `-0.3732`
- `market_context_high->fx_4h` score `-1.6405` n `83` status `ready` deltaP `-0.799` edge `-0.0041` maxDD `-0.516`
- `news_risk_high->equity_1h` score `-1.6609` n `38` status `ready` deltaP `-3.4431` edge `-0.067` maxDD `-1.2095`
- `news_risk_high->crypto_major_1h` score `-1.689` n `38` status `ready` deltaP `-0.4491` edge `-0.0756` maxDD `-2.6389`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
