# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T22:52:33.044978+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8910`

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

- `market_context_high->commodity_4h` score `-0.3803` n `108` status `ready` deltaP `8.8584` edge `0.0102` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4532` n `109` status `ready` deltaP `-1.9557` edge `0.0014` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5096` n `109` status `ready` deltaP `0.6276` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5883` n `109` status `ready` deltaP `0.6276` edge `-0.0043` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.594` n `103` status `ready` deltaP `3.3804` edge `0.0191` maxDD `-2.2908`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.227` n `108` status `ready` deltaP `-2.439` edge `-0.0153` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3665` n `108` status `ready` deltaP `2.5068` edge `-0.0033` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5598` n `108` status `ready` deltaP `-13.0251` edge `-0.0094` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.6239` n `103` status `ready` deltaP `-0.3954` edge `-0.1057` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.7958` n `109` status `ready` deltaP `-3.6793` edge `-0.0708` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3352` n `109` status `ready` deltaP `-6.2627` edge `-0.0828` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4922` n `109` status `ready` deltaP `-15.3024` edge `-0.0763` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8123` n `108` status `ready` deltaP `-18.7218` edge `-0.1671` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9783` n `103` status `ready` deltaP `-1.0635` edge `-0.0219` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1041` n `108` status `ready` deltaP `-3.2351` edge `-0.1969` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3927` n `103` status `ready` deltaP `-19.6716` edge `-0.0828` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9576` n `108` status `ready` deltaP `1.722` edge `-0.1661` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.9558` n `103` status `ready` deltaP `-31.5273` edge `-1.0847` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.6043` n `103` status `ready` deltaP `-24.7059` edge `-1.3758` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
