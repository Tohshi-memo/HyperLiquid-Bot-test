# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T08:07:35.269700+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8043`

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

- `news_risk_high->unknown_4h` score `848.526` n `44` status `ready` deltaP `10.7123` edge `70.6463` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `19.5193` n `44` status `ready` deltaP `7.6211` edge `1.5929` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.3725` n `44` status `ready` deltaP `21.4939` edge `0.0057` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.338` n `37` status `ready` deltaP `29.3215` edge `0.0023` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.6475` n `44` status `ready` deltaP `11.5133` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5261` n `44` status `ready` deltaP `10.7538` edge `0.0105` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.4328` n `44` status `ready` deltaP `14.6896` edge `-0.0093` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.2989` n `89` status `ready` deltaP `1.9108` edge `0.0083` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.6225` n `44` status `ready` deltaP `-6.2194` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.6472` n `89` status `ready` deltaP `-1.0866` edge `-0.004` maxDD `-0.415`
- `market_context_high->commodity_4h` score `-0.7936` n `77` status `ready` deltaP `2.0273` edge `0.0213` maxDD `-0.4094`
- `market_context_high->crypto_alt_1h` score `-1.0663` n `89` status `ready` deltaP `1.6854` edge `-0.0456` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.168` n `89` status `ready` deltaP `-2.6593` edge `-0.0043` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.2757` n `77` status `ready` deltaP `-8.9722` edge `-0.0018` maxDD `-0.4881`
- `market_context_high->index_1h` score `-1.4096` n `89` status `ready` deltaP `-9.0998` edge `-0.0063` maxDD `-0.3732`
- `news_risk_high->crypto_major_4h` score `-1.6558` n `44` status `ready` deltaP `7.4141` edge `-0.1258` maxDD `-7.5397`
- `news_risk_high->index_1h` score `-1.7102` n `44` status `ready` deltaP `-13.16` edge `-0.0066` maxDD `-0.1878`
- `news_risk_high->commodity_1h` score `-1.8609` n `44` status `ready` deltaP `-14.5346` edge `-0.0054` maxDD `-0.222`
- `market_context_high->fx_4h` score `-1.9234` n `77` status `ready` deltaP `-4.1555` edge `-0.0053` maxDD `-0.516`
- `news_risk_high->equity_1h` score `-2.4048` n `44` status `ready` deltaP `-8.1383` edge `-0.0744` maxDD `-1.7397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
