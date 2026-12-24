# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T17:22:35.473390+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10539`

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

- `market_context_high->metal_24h` score `-0.1792` n `118` status `ready` deltaP `7.8831` edge `0.0403` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2493` n `140` status `ready` deltaP `6.095` edge `0.0061` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5231` n `140` status `ready` deltaP `0.8982` edge `-0.0007` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6516` n `140` status `ready` deltaP `7.4216` edge `-0.0021` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6975` n `140` status `ready` deltaP `4.486` edge `0.014` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0524` n `140` status `ready` deltaP `-2.8016` edge `-0.0097` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1144` n `140` status `ready` deltaP `-5.8014` edge `0.0035` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.8029` n `118` status `ready` deltaP `-9.8753` edge `-0.0132` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.3919` n `140` status `ready` deltaP `-8.4582` edge `0.007` maxDD `-12.5811`
- `market_context_high->commodity_24h` score `-2.6854` n `118` status `ready` deltaP `1.0211` edge `-0.0789` maxDD `-14.7753`
- `market_context_high->equity_1h` score `-2.8083` n `140` status `ready` deltaP `-4.5381` edge `-0.0224` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8305` n `140` status `ready` deltaP `6.0845` edge `-0.0961` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.3037` n `140` status `ready` deltaP `3.8197` edge `-0.0976` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.3375` n `118` status `ready` deltaP `-5.3584` edge `-0.0239` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7404` n `140` status `ready` deltaP `-6.2789` edge `-0.0864` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.3966` n `140` status `ready` deltaP `-5.0684` edge `-0.101` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.2074` n `118` status `ready` deltaP `-10.293` edge `-0.1975` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-33.7605` n `118` status `ready` deltaP `-24.4645` edge `-1.2938` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
