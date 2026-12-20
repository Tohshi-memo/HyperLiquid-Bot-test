# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T10:52:32.105562+00:00`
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

- `news_risk_high->unknown_4h` score `921.796` n `33` status `ready` deltaP `12.2321` edge `76.742` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `48.6216` n `33` status `ready` deltaP `3.3751` edge `4.0464` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `2.2329` n `33` status `ready` deltaP `22.7088` edge `0.0537` maxDD `-0.5216`
- `news_risk_high->commodity_4h` score `1.6676` n `33` status `ready` deltaP `26.8062` edge `-0.0066` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `1.1002` n `33` status `ready` deltaP `16.3673` edge `0.0041` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.7677` n `33` status `ready` deltaP `19.2212` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->fx_1h` score `-0.0094` n `33` status `ready` deltaP `4.2461` edge `0.0008` maxDD `-0.0917`
- `market_context_high->commodity_1h` score `-0.1922` n `100` status `ready` deltaP `2.1018` edge `0.0073` maxDD `-0.3427`
- `news_risk_high->crypto_major_1h` score `-0.2087` n `33` status `ready` deltaP `6.977` edge `-0.0233` maxDD `-1.6642`
- `news_risk_high->equity_1h` score `-0.4349` n `33` status `ready` deltaP `4.1327` edge `-0.0447` maxDD `-0.7554`
- `market_context_high->commodity_4h` score `-0.4577` n `88` status `ready` deltaP `3.7001` edge `0.0176` maxDD `-0.4094`
- `news_risk_high->metal_4h` score `-0.5112` n `33` status `ready` deltaP `-1.9725` edge `0.0089` maxDD `-0.0677`
- `market_context_high->fx_1h` score `-0.5806` n `100` status `ready` deltaP `-0.2994` edge `-0.0037` maxDD `-0.415`
- `news_risk_high->index_1h` score `-0.7235` n `33` status `ready` deltaP `-9.2225` edge `-0.0049` maxDD `-0.11`
- `market_context_high->metal_1h` score `-0.9684` n `100` status `ready` deltaP `-0.2994` edge `-0.0034` maxDD `-0.6911`
- `news_risk_high->index_4h` score `-1.053` n `33` status `ready` deltaP `-13.5024` edge `-0.0141` maxDD `-0.1374`
- `market_context_high->index_4h` score `-1.2086` n `88` status `ready` deltaP `-7.4418` edge `-0.0034` maxDD `-0.4881`
- `market_context_high->crypto_alt_1h` score `-1.357` n `100` status `ready` deltaP `-2.1497` edge `-0.0573` maxDD `-4.8541`
- `news_risk_high->commodity_1h` score `-1.5294` n `33` status `ready` deltaP `-20.5952` edge `-0.006` maxDD `-0.222`
- `market_context_high->fx_4h` score `-1.5808` n `88` status `ready` deltaP `-0.097` edge `-0.0038` maxDD `-0.516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
