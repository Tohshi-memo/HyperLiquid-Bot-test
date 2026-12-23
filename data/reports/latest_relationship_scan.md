# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T14:52:51.599394+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.326` n `118` status `ready` deltaP `2.3952` edge `-0.0012` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3647` n `102` status `ready` deltaP `5.627` edge `0.0152` maxDD `-2.9576`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.8166` n `116` status `ready` deltaP `3.5481` edge `-0.0166` maxDD `-1.2732`
- `market_context_high->commodity_1h` score `-0.9191` n `118` status `ready` deltaP `-5.9804` edge `-0.016` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.293` n `118` status `ready` deltaP `-2.7936` edge `-0.0075` maxDD `-1.1966`
- `market_context_high->commodity_24h` score `-1.611` n `102` status `ready` deltaP `-1.7668` edge `-0.0949` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6595` n `116` status `ready` deltaP `-13.7037` edge `-0.0137` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9458` n `118` status `ready` deltaP `-11.4153` edge `-0.0112` maxDD `-0.9877`
- `market_context_high->fx_24h` score `-2.4547` n `102` status `ready` deltaP `-1.0008` edge `-0.0136` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5195` n `116` status `ready` deltaP `-6.9018` edge `-0.03` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.5609` n `102` status `ready` deltaP `-17.8513` edge `-0.0572` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2485` n `116` status `ready` deltaP `-17.9615` edge `-0.1633` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.3925` n `116` status `ready` deltaP `-1.4824` edge `-0.2459` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1092` n `118` status `ready` deltaP `-17.5505` edge `-0.1102` maxDD `-10.5518`
- `market_context_high->crypto_alt_1h` score `-5.8969` n `118` status `ready` deltaP `-12.0648` edge `-0.1442` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.1367` n `118` status `ready` deltaP `-13.9095` edge `-0.1791` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.6894` n `116` status `ready` deltaP `-5.8347` edge `-0.2505` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.8734` n `102` status `ready` deltaP `-18.127` edge `-0.6102` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.7065` n `102` status `ready` deltaP `-31.4236` edge `-1.8576` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
