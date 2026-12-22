# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T09:37:36.036256+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8274`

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

- `market_context_high->metal_24h` score `0.2424` n `103` status `ready` deltaP `8.33` edge `0.0558` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4437` n `109` status `ready` deltaP `1.3761` edge `-0.0031` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.4898` n `109` status `ready` deltaP `-2.2551` edge `-0.0013` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5353` n `109` status `ready` deltaP `1.0767` edge `-0.0005` maxDD `-0.6911`
- `market_context_high->commodity_4h` score `-0.568` n `109` status `ready` deltaP `7.8178` edge `0.0015` maxDD `-0.4094`
- `market_context_high->index_1h` score `-0.7732` n `109` status `ready` deltaP `-6.4124` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.93` n `109` status `ready` deltaP `1.0685` edge `-0.0006` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3017` n `109` status `ready` deltaP `2.9118` edge `-0.0006` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.395` n `109` status `ready` deltaP `-10.3813` edge `-0.0059` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8799` n `109` status `ready` deltaP `-4.4278` edge `-0.0766` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.2118` n `103` status `ready` deltaP `-5.8809` edge `-0.1445` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.1877` n `109` status `ready` deltaP `-13.3563` edge `-0.0639` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.2998` n `109` status `ready` deltaP `-16.0354` edge `-0.1193` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.5701` n `109` status `ready` deltaP `-7.61` edge `-0.0934` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5769` n `103` status `ready` deltaP `2.0041` edge `-0.0089` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.9927` n `109` status `ready` deltaP `-3.2082` edge `-0.1828` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5249` n `103` status `ready` deltaP `-20.83` edge `-0.0861` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0758` n `109` status `ready` deltaP `0.4699` edge `-0.1676` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.9334` n `103` status `ready` deltaP `-29.9218` edge `-1.0102` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0967` n `103` status `ready` deltaP `-20.449` edge `-1.2109` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
