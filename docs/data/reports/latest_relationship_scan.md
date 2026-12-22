# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T14:07:45.510986+00:00`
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

- `market_context_high->metal_24h` score `0.2976` n `103` status `ready` deltaP `8.33` edge `0.0604` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3946` n `109` status `ready` deltaP `1.9749` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.515` n `109` status `ready` deltaP `1.3761` edge `0.0001` maxDD `-0.6911`
- `market_context_high->commodity_1h` score `-0.5155` n `109` status `ready` deltaP `-2.4048` edge `-0.0036` maxDD `-0.3836`
- `market_context_high->index_1h` score `-0.7226` n `109` status `ready` deltaP `-5.5142` edge `-0.005` maxDD `-0.4036`
- `market_context_high->commodity_4h` score `-0.7724` n `109` status `ready` deltaP `6.5982` edge `-0.0074` maxDD `-0.4094`
- `market_context_high->metal_4h` score `-0.8242` n `109` status `ready` deltaP `2.5928` edge `0.0028` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2639` n `109` status `ready` deltaP `3.3691` edge `-0.0005` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3184` n `109` status `ready` deltaP `-9.1618` edge `-0.0042` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7428` n `109` status `ready` deltaP `-3.3799` edge `-0.066` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.4191` n `103` status `ready` deltaP `-6.4017` edge `-0.1676` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0774` n `109` status `ready` deltaP `-14.0537` edge `-0.104` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.0786` n `109` status `ready` deltaP `-12.6078` edge `-0.0598` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.2944` n `109` status `ready` deltaP `-6.2627` edge `-0.0794` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6186` n `103` status `ready` deltaP `1.4832` edge `-0.0089` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0412` n `109` status `ready` deltaP `-3.3607` edge `-0.188` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4265` n `103` status `ready` deltaP `-20.83` edge `-0.0779` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1806` n `109` status `ready` deltaP `0.165` edge `-0.1743` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.391` n `103` status `ready` deltaP `-26.7968` edge `-0.9025` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0907` n `103` status `ready` deltaP `-19.9282` edge `-1.2136` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
