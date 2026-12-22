# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T00:07:31.220578+00:00`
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

- `market_context_high->commodity_4h` score `-0.4292` n `109` status `ready` deltaP `8.4275` edge `0.009` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4446` n `109` status `ready` deltaP `-1.806` edge `0.0015` maxDD `-0.3836`
- `market_context_high->metal_24h` score `-0.4479` n `103` status `ready` deltaP `4.247` edge `0.0255` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.5587` n `109` status `ready` deltaP `0.0288` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6303` n `109` status `ready` deltaP `-0.1209` edge `-0.0047` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.2041` n `109` status `ready` deltaP `-2.1328` edge `-0.0144` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.35` n `109` status `ready` deltaP `2.6069` edge `-0.0026` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5768` n `109` status `ready` deltaP `-13.2776` edge `-0.0099` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.7111` n `103` status `ready` deltaP `-1.262` edge `-0.1111` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8114` n `109` status `ready` deltaP `-3.6793` edge `-0.0728` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.3724` n `109` status `ready` deltaP `-6.2627` edge `-0.0859` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.5185` n `109` status `ready` deltaP `-15.4521` edge `-0.0775` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8168` n `109` status `ready` deltaP `-18.6269` edge `-0.1683` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8754` n `103` status `ready` deltaP `-0.1969` edge `-0.0191` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.1692` n `109` status `ready` deltaP `-3.5131` edge `-0.2034` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4908` n `103` status `ready` deltaP `-20.5381` edge `-0.0852` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0035` n `109` status `ready` deltaP `1.6894` edge `-0.1697` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.1296` n `103` status `ready` deltaP `-32.3939` edge `-1.0934` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4451` n `103` status `ready` deltaP `-24.3593` edge `-1.3577` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
