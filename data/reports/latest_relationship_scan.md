# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T00:37:46.023650+00:00`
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

- `market_context_high->metal_24h` score `-0.3865` n `103` status `ready` deltaP `4.5936` edge `0.0283` maxDD `-2.2908`
- `market_context_high->commodity_1h` score `-0.4454` n `109` status `ready` deltaP `-1.806` edge `0.0014` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4596` n `109` status `ready` deltaP `8.1226` edge `0.0085` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5587` n `109` status `ready` deltaP `0.0288` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6124` n `109` status `ready` deltaP `0.1785` edge `-0.0044` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8962` n `109` status `ready` deltaP `-8.6579` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1986` n `109` status `ready` deltaP `-2.1328` edge `-0.0137` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3464` n `109` status `ready` deltaP `2.6069` edge `-0.0023` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5871` n `109` status `ready` deltaP `-13.43` edge `-0.0102` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.7463` n `103` status `ready` deltaP `-1.6086` edge `-0.1133` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8122` n `109` status `ready` deltaP `-3.6793` edge `-0.0729` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3772` n `109` status `ready` deltaP `-6.2627` edge `-0.0863` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.491` n `109` status `ready` deltaP `-15.3024` edge `-0.0762` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8286` n `109` status `ready` deltaP `-18.7793` edge `-0.1688` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8368` n `103` status `ready` deltaP `0.1497` edge `-0.0182` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1873` n `109` status `ready` deltaP `-3.6656` edge `-0.2047` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5329` n `103` status `ready` deltaP `-20.8847` edge `-0.0864` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0698` n `109` status `ready` deltaP `1.3845` edge `-0.1732` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.2065` n `103` status `ready` deltaP `-32.7405` edge `-1.0975` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4123` n `103` status `ready` deltaP `-24.3593` edge `-1.3535` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
