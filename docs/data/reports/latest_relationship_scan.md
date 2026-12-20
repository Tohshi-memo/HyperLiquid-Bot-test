# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T19:07:30.403310+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10044`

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

- `market_context_high->commodity_24h` score `3.3086` n `41` status `ready` deltaP `36.6657` edge `0.0744` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.5539` n `41` status `ready` deltaP `19.4066` edge `-0.0161` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.218` n `100` status `ready` deltaP `8.6408` edge `0.0154` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2372` n `100` status `ready` deltaP `1.281` edge `0.007` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6475` n `100` status `ready` deltaP `-1.1211` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8487` n `100` status `ready` deltaP `3.2055` edge `-0.0029` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9385` n `100` status `ready` deltaP `0.0747` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.2144` n `41` status `ready` deltaP `-16.9929` edge `0.0472` maxDD `-2.1685`
- `market_context_high->crypto_alt_1h` score `-1.3414` n `100` status `ready` deltaP `-1.9253` edge `-0.0568` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3704` n `100` status `ready` deltaP `-10.0548` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5764` n `100` status `ready` deltaP `-11.1211` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0069` n `100` status `ready` deltaP `-5.2938` edge `-0.0062` maxDD `-1.7265`
- `market_context_high->index_24h` score `-2.3589` n `41` status `ready` deltaP `-24.2719` edge `-0.0134` maxDD `-0.843`
- `market_context_high->crypto_major_1h` score `-2.5355` n `100` status `ready` deltaP `-2.8221` edge `-0.0619` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2521` n `100` status `ready` deltaP `-14.5127` edge `-0.0657` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3625` n `100` status `ready` deltaP `-16.2725` edge `-0.1179` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1554` n `100` status `ready` deltaP `-5.446` edge `-0.1937` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.3686` n `41` status `ready` deltaP `-3.0647` edge `-0.3765` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-5.7946` n `100` status `ready` deltaP `1.9452` edge `-0.154` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-8.7034` n `41` status `ready` deltaP `-32.5908` edge `-0.6112` maxDD `-13.6543`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
