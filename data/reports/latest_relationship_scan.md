# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T22:07:39.017274+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10475`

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

- `market_context_high->metal_24h` score `0.261` n `136` status `ready` deltaP `10.6413` edge `0.0586` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2524` n `140` status `ready` deltaP `5.9453` edge `0.0067` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4803` n `140` status `ready` deltaP `1.6467` edge `-0.0002` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5522` n `140` status `ready` deltaP `8.7936` edge `0.0015` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7307` n `140` status `ready` deltaP `4.0287` edge `0.0128` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9909` n `140` status `ready` deltaP `-1.7537` edge `-0.0088` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1119` n `140` status `ready` deltaP `-5.649` edge `0.0028` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5935` n `136` status `ready` deltaP `-6.3419` edge `-0.0099` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8399` n `140` status `ready` deltaP `-2.2387` edge `-0.0041` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.5128` n `140` status `ready` deltaP `-8.4582` edge `-0.0085` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.7364` n `140` status `ready` deltaP `-3.7896` edge `-0.0214` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8511` n `140` status `ready` deltaP `5.7796` edge `-0.0967` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2148` n `140` status `ready` deltaP `3.8197` edge `-0.0862` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.7773` n `136` status `ready` deltaP `-0.0204` edge `-0.0128` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5869` n `140` status `ready` deltaP `-5.8298` edge `-0.0766` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-4.7982` n `136` status `ready` deltaP `-4.1463` edge `-0.1204` maxDD `-24.3688`
- `market_context_high->equity_24h` score `-5.1153` n `136` status `ready` deltaP `-3.0024` edge `-0.1061` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.2886` n `140` status `ready` deltaP `-5.0684` edge `-0.092` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.8977` n `136` status `ready` deltaP `-17.8819` edge `-1.0753` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
