# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T14:22:40.831620+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8250`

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

- `market_context_high->metal_24h` score `0.2952` n `103` status `ready` deltaP `8.33` edge `0.0602` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3814` n `109` status `ready` deltaP `2.1246` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.507` n `109` status `ready` deltaP `-2.2551` edge `-0.0035` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5252` n `109` status `ready` deltaP `1.2264` edge `-0.0002` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7319` n `109` status `ready` deltaP `-5.6639` edge `-0.0052` maxDD `-0.4036`
- `market_context_high->commodity_4h` score `-0.7965` n `109` status `ready` deltaP `6.4458` edge `-0.0084` maxDD `-0.4094`
- `market_context_high->metal_4h` score `-0.8162` n `109` status `ready` deltaP `2.7453` edge `0.0028` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2639` n `109` status `ready` deltaP `3.3691` edge `-0.0005` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3199` n `109` status `ready` deltaP `-9.1618` edge `-0.0044` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.756` n `109` status `ready` deltaP `-3.5296` edge `-0.0667` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.4238` n `103` status `ready` deltaP `-6.4017` edge `-0.1682` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0821` n `109` status `ready` deltaP `-14.0537` edge `-0.1046` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.1038` n `109` status `ready` deltaP `-12.7575` edge `-0.0609` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.3243` n `109` status `ready` deltaP `-6.4124` edge `-0.0809` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6186` n `103` status `ready` deltaP `1.4832` edge `-0.0089` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0537` n `109` status `ready` deltaP `-3.3607` edge `-0.1896` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4229` n `103` status `ready` deltaP `-20.83` edge `-0.0776` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.207` n `109` status `ready` deltaP `0.165` edge `-0.1765` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.3051` n `103` status `ready` deltaP `-26.6232` edge `-0.8965` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.1118` n `103` status `ready` deltaP `-19.9282` edge `-1.2163` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
