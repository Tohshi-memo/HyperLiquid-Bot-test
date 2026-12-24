# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T16:52:50.223657+00:00`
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

- `market_context_high->metal_1h` score `-0.2664` n `140` status `ready` deltaP `5.7956` edge `0.0059` maxDD `-0.9622`
- `market_context_high->metal_24h` score `-0.2674` n `116` status `ready` deltaP `7.4414` edge `0.0359` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.5324` n `140` status `ready` deltaP `0.7485` edge `-0.0009` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6634` n `140` status `ready` deltaP `7.2692` edge `-0.0026` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6772` n `140` status `ready` deltaP `-0.4491` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7109` n `140` status `ready` deltaP `4.3336` edge `0.0133` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0539` n `140` status `ready` deltaP `-2.8016` edge `-0.0099` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.116` n `140` status `ready` deltaP `-5.8014` edge `0.0033` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.868` n `116` status `ready` deltaP `-10.7519` edge `-0.0157` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.3903` n `140` status `ready` deltaP `-8.4582` edge `0.0072` maxDD `-12.5811`
- `market_context_high->commodity_24h` score `-2.4736` n `116` status `ready` deltaP `1.5505` edge `-0.0748` maxDD `-13.8799`
- `market_context_high->crypto_major_4h` score `-2.8188` n `140` status `ready` deltaP `6.0845` edge `-0.0946` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.8286` n `140` status `ready` deltaP `-4.6878` edge `-0.0231` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.3123` n `140` status `ready` deltaP `3.8197` edge `-0.0987` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.4189` n `116` status `ready` deltaP `-6.1362` edge `-0.0255` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7992` n `140` status `ready` deltaP `-6.4286` edge `-0.0903` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.4518` n `140` status `ready` deltaP `-5.2181` edge `-0.1046` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.511` n `116` status `ready` deltaP `-11.2428` edge `-0.2301` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-34.6181` n `116` status `ready` deltaP `-25.3592` edge `-1.3593` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
