# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T22:52:30.866584+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10451`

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

- `market_context_high->metal_24h` score `0.1893` n `136` status `ready` deltaP `10.1205` edge `0.0561` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2781` n `140` status `ready` deltaP `5.4962` edge `0.0064` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5044` n `140` status `ready` deltaP `1.1976` edge `-0.0003` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5348` n `140` status `ready` deltaP `9.0984` edge `0.0017` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7401` n `140` status `ready` deltaP `3.8763` edge `0.0126` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9737` n `140` status `ready` deltaP `-1.4543` edge `-0.0086` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1412` n `140` status `ready` deltaP `-6.1063` edge `0.0021` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5586` n `136` status `ready` deltaP `-5.8211` edge `-0.0089` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8265` n `140` status `ready` deltaP `-2.0863` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.5748` n `140` status `ready` deltaP `-8.9155` edge `-0.0134` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8023` n `140` status `ready` deltaP `-4.2387` edge `-0.0239` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.9614` n `140` status `ready` deltaP `5.3223` edge `-0.1078` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2791` n `140` status `ready` deltaP `3.3624` edge `-0.0914` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8273` n `136` status `ready` deltaP `-0.5412` edge `-0.0135` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6876` n `140` status `ready` deltaP `-6.2789` edge `-0.082` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-4.774` n `136` status `ready` deltaP `-4.1463` edge `-0.1173` maxDD `-24.3688`
- `market_context_high->equity_24h` score `-5.0568` n `136` status `ready` deltaP `-3.0024` edge `-0.0986` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.4193` n `140` status `ready` deltaP `-5.5175` edge `-0.0999` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.0082` n `136` status `ready` deltaP `-18.0556` edge `-1.0883` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
