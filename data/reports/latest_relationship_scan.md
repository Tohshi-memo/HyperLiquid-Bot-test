# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T01:07:31.131636+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11618`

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

- `news_risk_high->unknown_1h` score `23.5591` n `48` status `ready` deltaP `-0.6362` edge `1.9951` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.7409` n `39` status `ready` deltaP `27.1733` edge `0.2719` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1635` n `39` status `ready` deltaP `18.7735` edge `0.2109` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.9617` n `39` status `ready` deltaP `27.783` edge `0.0079` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.747` n `39` status `ready` deltaP `21.877` edge `0.036` maxDD `-0.2346`
- `news_risk_high->crypto_alt_1h` score `0.9151` n `48` status `ready` deltaP `13.6851` edge `0.0765` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.8124` n `48` status `ready` deltaP `13.6976` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4869` n `39` status `ready` deltaP `18.0387` edge `0.0001` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3792` n `139` status `ready` deltaP `12.1043` edge `0.0587` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.071` n `48` status `ready` deltaP `5.489` edge `-0.0039` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `-0.2428` n `48` status `ready` deltaP `3.8548` edge `0.0169` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3252` n `139` status `ready` deltaP `4.7097` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.453` n `139` status `ready` deltaP `2.0355` edge `0.0007` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4811` n `139` status `ready` deltaP `9.3638` edge `0.028` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5131` n `139` status `ready` deltaP `1.5573` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5733` n `139` status `ready` deltaP `8.8535` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9552` n `139` status `ready` deltaP `-3.4754` edge `0.0084` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0343` n `139` status `ready` deltaP `-1.0309` edge `0.0076` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0613` n `139` status `ready` deltaP `-2.9133` edge `-0.0101` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.345` n `48` status `ready` deltaP `-12.1881` edge `-0.0033` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
