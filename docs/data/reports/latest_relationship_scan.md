# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T21:37:42.849108+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10485`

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

- `market_context_high->metal_24h` score `0.2749` n `135` status `ready` deltaP `10.6944` edge `0.0594` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2353` n `140` status `ready` deltaP `6.2447` edge `0.0069` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4631` n `140` status `ready` deltaP `1.9461` edge `0.0` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5609` n `140` status `ready` deltaP `8.6411` edge `0.0014` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6389` n `140` status `ready` deltaP `0.0` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7109` n `140` status `ready` deltaP `4.3336` edge `0.0133` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9986` n `140` status `ready` deltaP `-1.9034` edge `-0.0088` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1096` n `140` status `ready` deltaP `-5.649` edge `0.0031` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.5909` n `135` status `ready` deltaP `-6.3078` edge `-0.0098` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8387` n `140` status `ready` deltaP `-2.2387` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4909` n `140` status `ready` deltaP `-8.4582` edge `-0.0057` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6836` n `140` status `ready` deltaP `-3.4902` edge `-0.019` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8245` n `140` status `ready` deltaP `5.7796` edge `-0.0933` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2125` n `140` status `ready` deltaP `3.8197` edge `-0.0859` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.7867` n `135` status `ready` deltaP `-0.0926` edge `-0.0131` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.545` n `140` status `ready` deltaP `-5.5304` edge `-0.0751` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-4.6803` n `135` status `ready` deltaP `-3.8195` edge `-0.1186` maxDD `-23.8116`
- `market_context_high->equity_24h` score `-5.1602` n `135` status `ready` deltaP `-3.3564` edge `-0.1095` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.2298` n `140` status `ready` deltaP `-4.769` edge `-0.0891` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-19.9615` n `135` status `ready` deltaP `-17.9977` edge `-1.0827` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
