# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T01:37:32.170497+00:00`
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

- `news_risk_high->unknown_1h` score `17.6455` n `50` status `ready` deltaP `0.1138` edge `1.4973` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.7721` n `39` status `ready` deltaP `27.1733` edge `0.2745` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1767` n `39` status `ready` deltaP `18.7735` edge `0.212` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.9885` n `39` status `ready` deltaP `28.0879` edge `0.0081` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.747` n `39` status `ready` deltaP `21.877` edge `0.036` maxDD `-0.2346`
- `news_risk_high->crypto_alt_1h` score `1.0785` n `50` status `ready` deltaP `15.1018` edge `0.088` maxDD `-1.3663`
- `news_risk_high->fx_1h` score `0.7832` n `50` status `ready` deltaP `13.3473` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4861` n `39` status `ready` deltaP `18.0387` edge `0.0` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3792` n `139` status `ready` deltaP `12.1043` edge `0.0587` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.16` n `50` status `ready` deltaP `7.1557` edge `-0.0036` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.0352` n `50` status `ready` deltaP `5.6048` edge `0.0284` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3252` n `139` status `ready` deltaP `4.7097` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.453` n `139` status `ready` deltaP `2.0355` edge `0.0007` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4616` n `139` status `ready` deltaP `9.7104` edge `0.0282` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5733` n `139` status `ready` deltaP `8.8535` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9473` n `139` status `ready` deltaP `-3.323` edge `0.0084` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0169` n `139` status `ready` deltaP `-0.726` edge `0.0078` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0613` n `139` status `ready` deltaP `-2.9133` edge `-0.0101` maxDD `-2.19`
- `market_context_high->equity_24h` score `-1.4235` n `139` status `ready` deltaP `5.9237` edge `0.3077` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
