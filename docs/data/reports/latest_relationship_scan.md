# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T08:52:43.378828+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `70.8734` n `30` status `ready` deltaP `5.8284` edge `5.8907` maxDD `-1.2083`
- `news_risk_high->metal_1h` score `0.858` n `30` status `ready` deltaP `13.8224` edge `0.0007` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.7564` n `30` status `ready` deltaP `16.0679` edge `0.0026` maxDD `-0.0197`
- `market_context_high->metal_24h` score `0.0681` n `140` status `ready` deltaP `9.9555` edge `0.0471` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `0.0666` n `30` status `ready` deltaP `5.7685` edge `0.0205` maxDD `-1.3663`
- `market_context_high->metal_1h` score `-0.3521` n `140` status `ready` deltaP `4.2986` edge `0.0049` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4616` n `140` status `ready` deltaP `2.0958` edge `-0.0008` maxDD `-0.7879`
- `news_risk_high->crypto_major_1h` score `-0.4792` n `30` status `ready` deltaP `3.2236` edge `-0.0201` maxDD `-2.3599`
- `market_context_high->commodity_4h` score `-0.6206` n `140` status `ready` deltaP `8.1838` edge `-0.0032` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.688` n `140` status `ready` deltaP `-0.5988` edge `-0.0022` maxDD `-0.4246`
- `news_risk_high->commodity_1h` score `-0.8553` n `30` status `ready` deltaP `-8.0938` edge `-0.0019` maxDD `-0.3036`
- `market_context_high->commodity_1h` score `-1.0072` n `140` status `ready` deltaP `-1.9034` edge `-0.0099` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0205` n `140` status `ready` deltaP `-0.2396` edge `0.0041` maxDD `-2.3332`
- `market_context_high->index_4h` score `-1.0992` n `140` status `ready` deltaP `-5.3441` edge `0.0024` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.1517` n `140` status `ready` deltaP `-0.6958` edge `0.0091` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6475` n `140` status `ready` deltaP `-0.1045` edge `-0.0023` maxDD `-1.0771`
- `news_risk_high->index_1h` score `-2.3706` n `30` status `ready` deltaP `-24.5709` edge `-0.0067` maxDD `-0.1638`
- `news_risk_high->equity_1h` score `-2.5374` n `30` status `ready` deltaP `-15.8782` edge `-0.0499` maxDD `-1.1221`
- `market_context_high->equity_4h` score `-2.591` n `140` status `ready` deltaP `-8.7631` edge `-0.0165` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8766` n `140` status `ready` deltaP `-4.6878` edge `-0.0271` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
