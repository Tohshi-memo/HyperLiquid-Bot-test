# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T19:37:39.702764+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.3129` n `107` status `ready` deltaP `0.3176` edge `0.004` maxDD `-0.3648`
- `market_context_high->commodity_4h` score `-0.3512` n `103` status `ready` deltaP `9.0871` edge `0.0111` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5095` n `107` status `ready` deltaP `2.037` edge `-0.0036` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.5966` n `107` status `ready` deltaP `-0.4309` edge `-0.0038` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.7229` n `100` status `ready` deltaP `2.7889` edge `0.0123` maxDD `-2.2908`
- `market_context_high->fx_4h` score `-0.8884` n `103` status `ready` deltaP `2.6522` edge `-0.0043` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3736` n `103` status `ready` deltaP `-5.0187` edge `-0.0169` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.3882` n `107` status `ready` deltaP `-8.8057` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->commodity_24h` score `-1.5103` n `100` status `ready` deltaP `0.5606` edge `-0.0975` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.5388` n `107` status `ready` deltaP `-1.6243` edge `-0.0565` maxDD `-6.3958`
- `market_context_high->index_4h` score `-1.5954` n `103` status `ready` deltaP `-13.7402` edge `-0.0092` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.9225` n `107` status `ready` deltaP `-4.6911` edge `-0.0692` maxDD `-7.7789`
- `market_context_high->equity_1h` score `-3.3629` n `107` status `ready` deltaP `-14.7168` edge `-0.0706` maxDD `-3.5892`
- `market_context_high->equity_4h` score `-3.7048` n `103` status `ready` deltaP `-18.8432` edge `-0.1525` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.9645` n `100` status `ready` deltaP `-2.2941` edge `-0.0286` maxDD `-5.252`
- `market_context_high->crypto_alt_4h` score `-4.0102` n `103` status `ready` deltaP `-4.73` edge `-0.1749` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3036` n `100` status `ready` deltaP `-19.3979` edge `-0.0772` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8358` n `103` status `ready` deltaP `1.0552` edge `-0.1515` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.5687` n `100` status `ready` deltaP `-23.9239` edge `-1.3568` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.6086` n `100` status `ready` deltaP `-31.7024` edge `-1.0546` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
