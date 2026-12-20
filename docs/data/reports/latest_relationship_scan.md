# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T09:07:31.008359+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8089`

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

- `news_risk_high->unknown_4h` score `868.2396` n `40` status `ready` deltaP `10.4878` edge `72.2906` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `28.7078` n `40` status `ready` deltaP `6.4072` edge `2.3667` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.0997` n `33` status `ready` deltaP `26.3731` edge `-0.0086` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7551` n `40` status `ready` deltaP `18.9939` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.6375` n `40` status `ready` deltaP `18.4756` edge `-0.0083` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5117` n `40` status `ready` deltaP `12.6497` edge `0.0028` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.2111` n `40` status `ready` deltaP `6.8902` edge `0.01` maxDD `-0.0677`
- `news_risk_high->crypto_major_4h` score `-0.0606` n `40` status `ready` deltaP `12.7134` edge `-0.0297` maxDD `-3.0258`
- `market_context_high->commodity_1h` score `-0.1701` n `93` status `ready` deltaP `3.4914` edge `0.0085` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.3641` n `40` status `ready` deltaP `-2.5` edge `0.0003` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.4883` n `81` status `ready` deltaP `2.7966` edge `0.0197` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5148` n `93` status `ready` deltaP `0.5376` edge `-0.0038` maxDD `-0.415`
- `market_context_high->metal_1h` score `-1.1547` n `93` status `ready` deltaP `-2.5385` edge `-0.004` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.1622` n `81` status `ready` deltaP `-6.76` edge `-0.002` maxDD `-0.4881`
- `news_risk_high->commodity_1h` score `-1.173` n `40` status `ready` deltaP `-13.8473` edge `-0.0053` maxDD `-0.222`
- `market_context_high->index_1h` score `-1.3701` n `93` status `ready` deltaP `-8.6359` edge `-0.0061` maxDD `-0.3732`
- `news_risk_high->index_4h` score `-1.4112` n `40` status `ready` deltaP `-19.939` edge `-0.0161` maxDD `-0.2184`
- `market_context_high->crypto_alt_1h` score `-1.669` n `93` status `ready` deltaP `1.3135` edge `-0.0455` maxDD `-4.8541`
- `market_context_high->fx_4h` score `-1.7137` n `81` status `ready` deltaP `-1.6542` edge `-0.0045` maxDD `-0.516`
- `news_risk_high->fx_24h` score `-1.828` n `33` status `ready` deltaP `-14.1414` edge `-0.0316` maxDD `-1.3458`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
