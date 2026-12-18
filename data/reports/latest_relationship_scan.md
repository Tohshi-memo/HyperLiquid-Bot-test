# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T10:52:30.731129+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5570`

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

- `news_risk_high->unknown_4h` score `965.878` n `39` status `ready` deltaP `6.637` edge `80.4528` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `476.3233` n `31` status `ready` deltaP `3.6458` edge `39.6693` maxDD `0.0`
- `news_risk_high->unknown_24h` score `427.3642` n `39` status `ready` deltaP `-4.0465` edge `35.6504` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.5554` n `36` status `ready` deltaP `5.489` edge `21.3622` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `42.0184` n `39` status `ready` deltaP `9.3352` edge `3.4564` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.4616` n `31` status `ready` deltaP `19.4052` edge `0.7251` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.6462` n `31` status `ready` deltaP `19.058` edge `0.5884` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0615` n `31` status `ready` deltaP `35.4615` edge `0.1952` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.153` n `31` status `ready` deltaP `25.2633` edge `0.1361` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `3.0178` n `36` status `ready` deltaP `30.0233` edge `0.0724` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7606` n `31` status `ready` deltaP `18.246` edge `0.1936` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3992` n `31` status `ready` deltaP `27.5202` edge `0.041` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4841` n `36` status `ready` deltaP `11.5684` edge `0.0787` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4717` n `36` status `ready` deltaP `16.9661` edge `0.0313` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2847` n `39` status `ready` deltaP `19.051` edge `0.0142` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.0171` n `39` status `ready` deltaP `17.0967` edge `0.0054` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9403` n `39` status `ready` deltaP `22.062` edge `-0.0003` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.3457` n `39` status `ready` deltaP `9.8726` edge `0.0042` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.3447` n `36` status `ready` deltaP `-9.0617` edge `0.1782` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.1103` n `39` status `ready` deltaP `6.8676` edge `0.0015` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
