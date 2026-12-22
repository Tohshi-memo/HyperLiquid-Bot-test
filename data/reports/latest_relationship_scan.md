# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T02:52:57.153743+00:00`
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

- `market_context_high->metal_24h` score `-0.1614` n `103` status `ready` deltaP `6.073` edge `0.0372` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.377` n `109` status `ready` deltaP `8.8848` edge `0.0103` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4384` n `109` status `ready` deltaP `-1.6563` edge `0.0013` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.5179` n `109` status `ready` deltaP `0.4779` edge `-0.0033` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6062` n `109` status `ready` deltaP `0.1785` edge `-0.0036` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.9001` n `109` status `ready` deltaP `-8.6579` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1444` n `109` status `ready` deltaP `-1.6754` edge `-0.0098` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3041` n `109` status `ready` deltaP `2.9118` edge `-0.0008` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5672` n `109` status `ready` deltaP `-12.9727` edge `-0.0107` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8519` n `109` status `ready` deltaP `-3.9787` edge `-0.076` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.861` n `103` status `ready` deltaP `-2.9295` edge `-0.1192` maxDD `-2.3222`
- `market_context_high->crypto_major_1h` score `-3.388` n `109` status `ready` deltaP `-6.2627` edge `-0.0872` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5185` n `109` status `ready` deltaP `-15.4521` edge `-0.0775` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.6539` n `103` status `ready` deltaP `1.6569` edge `-0.013` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8214` n `109` status `ready` deltaP `-18.6269` edge `-0.1689` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.1763` n `109` status `ready` deltaP `-3.5131` edge `-0.2043` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6791` n `103` status `ready` deltaP `-21.8716` edge `-0.092` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.3328` n `109` status `ready` deltaP `0.3174` edge `-0.188` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.341` n `103` status `ready` deltaP `-24.4421` edge `-1.3438` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.6093` n `103` status `ready` deltaP `-33.7413` edge `-1.1244` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
