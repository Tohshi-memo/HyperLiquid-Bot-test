# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T01:22:29.725029+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11620`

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

- `news_risk_high->unknown_1h` score `20.4265` n `49` status `ready` deltaP `-0.2535` edge `1.7315` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.7613` n `39` status `ready` deltaP `27.1733` edge `0.2736` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1719` n `39` status `ready` deltaP `18.7735` edge `0.2116` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.9751` n `39` status `ready` deltaP `27.9354` edge `0.008` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.747` n `39` status `ready` deltaP `21.877` edge `0.036` maxDD `-0.2346`
- `news_risk_high->crypto_alt_1h` score `1.0042` n `49` status `ready` deltaP `14.4079` edge `0.0831` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.7211` n `49` status `ready` deltaP `12.5718` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4861` n `39` status `ready` deltaP `18.0387` edge `0.0` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3792` n `139` status `ready` deltaP `12.1043` edge `0.0587` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1167` n `49` status `ready` deltaP `6.3394` edge `-0.0037` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `-0.0862` n `49` status `ready` deltaP `4.7477` edge `0.024` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3252` n `139` status `ready` deltaP `4.7097` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.453` n `139` status `ready` deltaP `2.0355` edge `0.0007` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4714` n `139` status `ready` deltaP `9.5371` edge `0.0281` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5733` n `139` status `ready` deltaP `8.8535` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9552` n `139` status `ready` deltaP `-3.4754` edge `0.0084` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0256` n `139` status `ready` deltaP `-0.8785` edge `0.0077` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0613` n `139` status `ready` deltaP `-2.9133` edge `-0.0101` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.4029` n `49` status `ready` deltaP `-12.9109` edge `-0.0033` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
