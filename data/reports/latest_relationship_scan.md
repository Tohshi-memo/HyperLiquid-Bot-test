# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T04:22:33.756023+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10826`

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

- `market_context_high->metal_24h` score `-0.1632` n `139` status `ready` deltaP `7.6789` edge `0.043` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.31` n `140` status `ready` deltaP `5.0471` edge `0.0053` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4943` n `140` status `ready` deltaP `1.497` edge `-0.001` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5284` n `140` status `ready` deltaP `9.2509` edge `0.0015` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6149` n `140` status `ready` deltaP `0.2994` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.883` n `140` status `ready` deltaP `1.8946` edge `0.0075` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9356` n `140` status `ready` deltaP `-0.7058` edge `-0.0087` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.2424` n `140` status `ready` deltaP `-7.7831` edge `0.0003` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.364` n `139` status `ready` deltaP `-3.3848` edge `-0.0002` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6851` n `140` status `ready` deltaP `-0.4094` edge `-0.0034` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.8363` n `140` status `ready` deltaP `-11.0497` edge `-0.0327` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8994` n `140` status `ready` deltaP `-4.8375` edge `-0.028` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5452` n `140` status `ready` deltaP `3.0357` edge `-0.1674` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.6235` n `140` status `ready` deltaP `1.9905` edge `-0.1264` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8781` n `139` status `ready` deltaP `-1.0554` edge `-0.0143` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-4.2567` n `139` status `ready` deltaP `-1.9709` edge `-0.0029` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.8076` n `140` status `ready` deltaP `-6.728` edge `-0.089` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-4.9684` n `139` status `ready` deltaP `-4.9248` edge `-0.1066` maxDD `-25.8032`
- `market_context_high->crypto_major_1h` score `-5.6628` n `140` status `ready` deltaP `-6.4157` edge `-0.1142` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.268` n `139` status `ready` deltaP `-16.7067` edge `-1.0024` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
