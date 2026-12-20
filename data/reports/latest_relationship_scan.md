# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T11:07:26.597848+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8400`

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

- `news_risk_high->unknown_4h` score `745.8896` n `32` status `ready` deltaP `12.0427` edge `62.0844` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `52.2457` n `32` status `ready` deltaP `2.8069` edge `4.3522` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `2.1051` n `32` status `ready` deltaP `21.9512` edge `0.0481` maxDD `-0.5216`
- `news_risk_high->commodity_4h` score `1.6097` n `32` status `ready` deltaP `26.1433` edge `-0.007` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `1.0252` n `32` status `ready` deltaP `15.4753` edge `0.0038` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.721` n `32` status `ready` deltaP `18.3689` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->fx_1h` score `-0.0848` n `32` status `ready` deltaP `2.8256` edge `0.0006` maxDD `-0.0917`
- `market_context_high->commodity_1h` score `-0.1922` n `100` status `ready` deltaP `2.1018` edge `0.0073` maxDD `-0.3427`
- `news_risk_high->crypto_major_1h` score `-0.287` n `32` status `ready` deltaP `5.8009` edge `-0.0255` maxDD `-1.6642`
- `news_risk_high->equity_1h` score `-0.3211` n `32` status `ready` deltaP `5.9319` edge `-0.0421` maxDD `-0.7554`
- `market_context_high->commodity_4h` score `-0.4342` n `89` status `ready` deltaP `4.1981` edge `0.0173` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5806` n `100` status `ready` deltaP `-0.2994` edge `-0.0037` maxDD `-0.415`
- `news_risk_high->metal_4h` score `-0.6435` n `32` status `ready` deltaP `-3.5823` edge `0.0086` maxDD `-0.0677`
- `news_risk_high->index_1h` score `-0.6546` n `32` status `ready` deltaP `-7.8967` edge `-0.0049` maxDD `-0.11`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `news_risk_high->index_4h` score `-1.1436` n `32` status `ready` deltaP `-15.2439` edge `-0.0141` maxDD `-0.1374`
- `market_context_high->index_4h` score `-1.228` n `89` status `ready` deltaP `-7.8001` edge `-0.0035` maxDD `-0.4881`
- `market_context_high->crypto_alt_1h` score `-1.3547` n `100` status `ready` deltaP `-2.1497` edge `-0.057` maxDD `-4.8541`
- `news_risk_high->commodity_1h` score `-1.4802` n `32` status `ready` deltaP `-19.6482` edge `-0.006` maxDD `-0.222`
- `market_context_high->fx_4h` score `-1.5365` n `89` status `ready` deltaP `0.4265` edge `-0.0036` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
