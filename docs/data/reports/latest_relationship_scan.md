# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T20:52:33.164521+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10529`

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

- `market_context_high->metal_24h` score `0.2354` n `132` status `ready` deltaP `10.3062` edge `0.0587` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2166` n `140` status `ready` deltaP `6.5441` edge `0.0073` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4382` n `140` status `ready` deltaP `2.3952` edge `0.0002` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5664` n `140` status `ready` deltaP `8.6411` edge `0.0007` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6269` n `140` status `ready` deltaP `0.1497` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6975` n `140` status `ready` deltaP `4.486` edge `0.014` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.008` n `140` status `ready` deltaP `-2.0531` edge `-0.009` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1041` n `140` status `ready` deltaP `-5.649` edge `0.0038` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5513` n `132` status `ready` deltaP `-5.6503` edge `-0.0091` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8363` n `140` status `ready` deltaP `-2.2387` edge `-0.0038` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4551` n `140` status `ready` deltaP `-8.4582` edge `-0.0011` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6129` n `140` status `ready` deltaP `-3.0411` edge `-0.0161` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8199` n `140` status `ready` deltaP `5.7796` edge `-0.0927` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2249` n `140` status `ready` deltaP `3.8197` edge `-0.0875` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8655` n `132` status `ready` deltaP `-0.868` edge `-0.0145` maxDD `-5.4803`
- `market_context_high->commodity_24h` score `-4.3061` n `132` status `ready` deltaP `-2.8094` edge `-0.1115` maxDD `-22.0799`
- `market_context_high->crypto_alt_1h` score `-4.5042` n `140` status `ready` deltaP `-5.231` edge `-0.0737` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.1783` n `140` status `ready` deltaP `-4.4696` edge `-0.0868` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.2382` n `132` status `ready` deltaP `-4.4507` edge `-0.1122` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.2506` n `132` status `ready` deltaP `-18.9078` edge `-1.1137` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
