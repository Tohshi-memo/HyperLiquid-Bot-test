# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T23:52:31.117420+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8495`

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

- `news_risk_high->unknown_4h` score `772.1246` n `46` status `ready` deltaP `8.5698` edge `64.2938` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `222.737` n `39` status `ready` deltaP `-2.1367` edge `18.5854` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.7082` n `46` status `ready` deltaP `8.9625` edge `4.0997` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.2771` n `46` status `ready` deltaP `20.4069` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1835` n `39` status `ready` deltaP `27.4439` edge `-0.005` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `1.1104` n `49` status `ready` deltaP `10.9787` edge `0.0433` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.8676` n `61` status `ready` deltaP `12.2877` edge `0.0155` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7052` n `46` status `ready` deltaP `12.295` edge `0.0025` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.4593` n `49` status `ready` deltaP `15.8817` edge `-0.0001` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.2821` n `46` status `ready` deltaP `7.9733` edge `0.0087` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2213` n `46` status `ready` deltaP `10.7569` edge `-0.0102` maxDD `-0.3182`
- `market_context_high->fx_1h` score `-0.2476` n `61` status `ready` deltaP `2.9081` edge `-0.0047` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.2911` n `61` status `ready` deltaP `9.7575` edge `-0.0158` maxDD `-3.5473`
- `market_context_high->index_4h` score `-0.6105` n `49` status `ready` deltaP `-1.2071` edge `0.0081` maxDD `-0.2659`
- `news_risk_high->fx_1h` score `-0.6164` n `46` status `ready` deltaP `-6.0726` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_4h` score `-0.7825` n `49` status `ready` deltaP `-3.4937` edge `0.0278` maxDD `-2.386`
- `market_context_high->metal_1h` score `-0.9536` n `61` status `ready` deltaP `-4.8469` edge `-0.0065` maxDD `-0.5858`
- `market_context_high->equity_1h` score `-1.5002` n `61` status `ready` deltaP `-1.7399` edge `-0.0555` maxDD `-1.967`
- `market_context_high->index_1h` score `-1.5459` n `61` status `ready` deltaP `-10.8201` edge `-0.0069` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.6309` n `46` status `ready` deltaP `-12.1388` edge `-0.0068` maxDD `-0.1878`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
