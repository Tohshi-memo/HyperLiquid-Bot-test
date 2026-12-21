# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T03:22:32.980753+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9226`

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

- `market_context_high->commodity_24h` score `0.11` n `74` status `ready` deltaP `15.7844` edge `-0.0105` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0855` n `103` status `ready` deltaP `12.8208` edge `0.0226` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2585` n `103` status `ready` deltaP `1.0072` edge `0.0061` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5941` n `103` status `ready` deltaP `0.186` edge `-0.0021` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7182` n `103` status `ready` deltaP `-1.9054` edge `-0.0041` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8874` n `103` status `ready` deltaP `2.5816` edge `-0.0037` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.3092` n `74` status `ready` deltaP `-5.0343` edge `0.0156` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3803` n `103` status `ready` deltaP `-5.8519` edge `-0.0122` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4291` n `103` status `ready` deltaP `-10.916` edge `-0.0067` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.4959` n `103` status `ready` deltaP `-10.1215` edge `-0.0063` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6295` n `103` status `ready` deltaP `-2.6496` edge `-0.0614` maxDD `-6.388`
- `market_context_high->fx_24h` score `-2.1527` n `74` status `ready` deltaP `-1.8648` edge `-0.0293` maxDD `-2.0125`
- `market_context_high->crypto_major_1h` score `-2.6656` n `103` status `ready` deltaP `-3.5478` edge `-0.0679` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.2151` n `74` status `ready` deltaP `-29.9678` edge `-0.0603` maxDD `-1.5022`
- `market_context_high->equity_1h` score `-3.2783` n `103` status `ready` deltaP `-13.9367` edge `-0.0685` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.5413` n `103` status `ready` deltaP `-17.2348` edge `-0.1344` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0207` n `103` status `ready` deltaP `-5.1115` edge `-0.1737` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.0219` n `103` status `ready` deltaP `-0.2364` edge `-0.1584` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-13.9097` n `74` status `ready` deltaP `-15.4087` edge `-0.9613` maxDD `-48.5419`
- `market_context_high->equity_24h` score `-15.0639` n `74` status `ready` deltaP `-42.9725` edge `-1.088` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
