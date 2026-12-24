# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T19:22:54.978507+00:00`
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

- `market_context_high->metal_24h` score `0.0969` n `126` status `ready` deltaP `9.3998` edge `0.0532` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2345` n `140` status `ready` deltaP `6.2447` edge `0.007` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4709` n `140` status `ready` deltaP `1.7964` edge `0.0` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6185` n `140` status `ready` deltaP `7.8789` edge `-0.0009` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6739` n `140` status `ready` deltaP `4.7909` edge `0.015` maxDD `-2.3332`
- `market_context_high->fx_1h` score `-0.7024` n `140` status `ready` deltaP `-0.7485` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0524` n `140` status `ready` deltaP `-2.8016` edge `-0.0097` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1018` n `140` status `ready` deltaP `-5.649` edge `0.0041` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.6046` n `126` status `ready` deltaP `-6.6468` edge `-0.0093` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9008` n `140` status `ready` deltaP `-3.0009` edge `-0.0041` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4067` n `140` status `ready` deltaP `-8.4582` edge `0.0051` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.662` n `140` status `ready` deltaP `-3.4902` edge `-0.0172` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8495` n `140` status `ready` deltaP `5.7796` edge `-0.0965` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2671` n `140` status `ready` deltaP `3.8197` edge `-0.0929` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.5633` n `126` status `ready` deltaP `-1.3393` edge `-0.096` maxDD `-18.4852`
- `market_context_high->fx_24h` score `-4.044` n `126` status `ready` deltaP `-2.6042` edge `-0.0178` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5474` n `140` status `ready` deltaP `-5.5304` edge `-0.0753` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.2226` n `140` status `ready` deltaP `-4.769` edge `-0.0885` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.5185` n `126` status `ready` deltaP `-6.7956` edge `-0.1325` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.7393` n `126` status `ready` deltaP `-21.1061` edge `-1.1617` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
