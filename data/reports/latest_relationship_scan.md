# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T01:37:31.621257+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->metal_24h` score `-0.2848` n `103` status `ready` deltaP `5.205` edge `0.0327` maxDD `-2.2908`
- `market_context_high->commodity_1h` score `-0.447` n `109` status `ready` deltaP `-1.806` edge `0.0012` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4608` n `109` status `ready` deltaP `8.1226` edge `0.0084` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5179` n `109` status `ready` deltaP `0.4779` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5906` n `109` status `ready` deltaP `0.4779` edge `-0.0036` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8985` n `109` status `ready` deltaP `-8.6579` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1703` n `109` status `ready` deltaP `-1.8279` edge `-0.0121` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3113` n `109` status `ready` deltaP `2.9118` edge `-0.0014` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5918` n `109` status `ready` deltaP `-13.43` edge `-0.0108` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.8093` n `103` status `ready` deltaP `-2.235` edge `-0.1172` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8145` n `109` status `ready` deltaP `-3.6793` edge `-0.0732` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3424` n `109` status `ready` deltaP `-6.113` edge `-0.0844` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5137` n `109` status `ready` deltaP `-15.4521` edge `-0.0771` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.7557` n `103` status `ready` deltaP `0.7888` edge `-0.0157` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8506` n `109` status `ready` deltaP `-18.9318` edge `-0.1706` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1976` n `109` status `ready` deltaP `-3.818` edge `-0.205` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6213` n `103` status `ready` deltaP `-21.5244` edge `-0.0895` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1868` n `109` status `ready` deltaP `0.9272` edge `-0.1799` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.3979` n `103` status `ready` deltaP `-24.4421` edge `-1.3511` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.446` n `103` status `ready` deltaP `-33.394` edge `-1.1131` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
