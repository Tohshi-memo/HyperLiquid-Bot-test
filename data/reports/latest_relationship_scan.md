# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T06:07:33.655522+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8374`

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

- `market_context_high->metal_24h` score `0.1246` n `103` status `ready` deltaP `7.9828` edge `0.0483` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2593` n `109` status `ready` deltaP `9.9519` edge `0.013` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3893` n `109` status `ready` deltaP `-0.9078` edge `0.0026` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.403` n `109` status `ready` deltaP `1.8252` edge `-0.0027` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5478` n `109` status `ready` deltaP `0.927` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8472` n `109` status `ready` deltaP `-7.7597` edge `-0.006` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9922` n `109` status `ready` deltaP `0.3063` edge `-0.0035` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.44` n `109` status `ready` deltaP `-10.991` edge `-0.0076` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8316` n `109` status `ready` deltaP `-4.1284` edge `-0.0724` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.9338` n `103` status `ready` deltaP `-3.6239` edge `-0.1239` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.3159` n `109` status `ready` deltaP `-14.2545` edge `-0.0686` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4538` n `109` status `ready` deltaP `-7.0112` edge `-0.0877` maxDD `-7.937`
- `market_context_high->equity_4h` score `-3.5218` n `109` status `ready` deltaP `-16.6452` edge `-0.1437` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5817` n `103` status `ready` deltaP `2.0041` edge `-0.0093` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.3833` n `109` status `ready` deltaP `-4.8851` edge `-0.2217` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5705` n `103` status `ready` deltaP `-20.83` edge `-0.0899` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.8304` n `109` status `ready` deltaP `-1.207` edge `-0.2193` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.9314` n `103` status `ready` deltaP `-22.8796` edge `-1.3017` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.0626` n `103` status `ready` deltaP `-32.3524` edge `-1.0881` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
