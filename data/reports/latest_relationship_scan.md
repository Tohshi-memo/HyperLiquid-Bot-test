# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T08:22:53.837754+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8099`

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

- `news_risk_high->unknown_4h` score `874.6685` n `43` status `ready` deltaP `10.5538` edge `72.8259` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `21.6107` n `43` status `ready` deltaP `7.304` edge `1.7693` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.3272` n `43` status `ready` deltaP `20.9125` edge `0.0058` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.2959` n `36` status `ready` deltaP `28.6458` edge `0.0014` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.5756` n `43` status `ready` deltaP `10.6148` edge `0.0029` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.5069` n `43` status `ready` deltaP `16.0699` edge `-0.009` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.4543` n `43` status `ready` deltaP `9.8553` edge `0.0105` maxDD `-0.0677`
- `market_context_high->commodity_1h` score `-0.2678` n `90` status `ready` deltaP `2.2854` edge `0.0084` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.4957` n `78` status `ready` deltaP `2.4742` edge `0.0209` maxDD `-0.4094`
- `news_risk_high->fx_1h` score `-0.5464` n `43` status `ready` deltaP `-5.3649` edge `0.0002` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.6132` n `90` status `ready` deltaP `-0.662` edge `-0.004` maxDD `-0.415`
- `market_context_high->crypto_alt_1h` score `-1.0431` n `90` status `ready` deltaP `2.0725` edge `-0.0452` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.1199` n `90` status `ready` deltaP `-2.0725` edge `-0.0042` maxDD `-0.6911`
- `news_risk_high->crypto_major_4h` score `-1.1633` n `43` status `ready` deltaP `8.6358` edge `-0.0943` maxDD `-5.9928`
- `market_context_high->index_4h` score `-1.2447` n `78` status `ready` deltaP `-8.392` edge `-0.0017` maxDD `-0.4881`
- `market_context_high->index_1h` score `-1.3574` n `90` status `ready` deltaP `-8.4631` edge `-0.0062` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-1.804` n `43` status `ready` deltaP `-13.8386` edge `-0.0053` maxDD `-0.222`
- `news_risk_high->index_1h` score `-1.8267` n `43` status `ready` deltaP `-14.5871` edge `-0.0068` maxDD `-0.1878`
- `market_context_high->fx_4h` score `-1.8703` n `78` status `ready` deltaP `-3.5061` edge `-0.0052` maxDD `-0.516`
- `news_risk_high->equity_1h` score `-2.3275` n `43` status `ready` deltaP `-7.0812` edge `-0.075` maxDD `-1.7397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
