# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T15:16:29.306553+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `11735`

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

- `news_risk_high->unknown_1h` score `24.6359` n `39` status `ready` deltaP `-1.8002` edge `2.0926` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.6264` n `37` status `ready` deltaP `29.1694` edge `0.23` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.2161` n `37` status `ready` deltaP `20.3815` edge `0.1908` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9081` n `37` status `ready` deltaP `23.0966` edge `0.0413` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7265` n `37` status `ready` deltaP `25.5933` edge `0.0029` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7813` n `39` status `ready` deltaP `13.0739` edge `-0.0007` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.4783` n `39` status `ready` deltaP `10.4906` edge `0.0418` maxDD `-1.3663`
- `market_context_high->metal_24h` score `0.372` n `140` status `ready` deltaP `12.2085` edge `0.0574` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3466` n `37` status `ready` deltaP `15.4747` edge `-0.0008` maxDD `-0.3012`
- `news_risk_high->crypto_major_1h` score `0.3341` n `39` status `ready` deltaP `10.2104` edge `0.0376` maxDD `-2.3599`
- `news_risk_high->fx_1h` score `0.3112` n `39` status `ready` deltaP `9.7229` edge `0.0009` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.4003` n `140` status `ready` deltaP `3.5501` edge `0.0037` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4094` n `140` status `ready` deltaP `2.994` edge `-0.0001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5567` n `140` status `ready` deltaP `8.946` edge `-0.0001` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5778` n `140` status `ready` deltaP `0.7485` edge `-0.002` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.8237` n `140` status `ready` deltaP `3.8103` edge `0.0211` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.9911` n `140` status `ready` deltaP `-3.8197` edge `0.0061` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-0.9987` n `140` status `ready` deltaP `-1.7537` edge `-0.0098` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.1077` n `140` status `ready` deltaP `-1.9164` edge `0.0041` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4156` n `39` status `ready` deltaP `-8.7134` edge `-0.0057` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
