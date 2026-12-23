# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T20:22:57.424845+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10189`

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

- `market_context_high->metal_24h` score `-0.2419` n `108` status `ready` deltaP `5.7871` edge `0.0382` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.2827` n `131` status `ready` deltaP `3.106` edge `-0.0015` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.6698` n `131` status `ready` deltaP `-0.1725` edge `-0.0031` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7239` n `119` status `ready` deltaP `5.3059` edge `-0.0122` maxDD `-1.6121`
- `market_context_high->fx_4h` score `-0.8093` n `119` status `ready` deltaP `3.8558` edge `0.0018` maxDD `-0.8341`
- `market_context_high->index_1h` score `-1.4581` n `131` status `ready` deltaP `-5.8749` edge `-0.0075` maxDD `-0.9877`
- `market_context_high->index_4h` score `-1.5132` n `119` status `ready` deltaP `-11.7903` edge `-0.0077` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9919` n `131` status `ready` deltaP `-6.5331` edge `-0.0154` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.2311` n `108` status `ready` deltaP `-14.5834` edge `-0.0367` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.2546` n `119` status `ready` deltaP `-5.0753` edge `-0.0201` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-2.924` n `108` status `ready` deltaP `-1.2152` edge `-0.0991` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.7595` n `119` status `ready` deltaP `-16.8323` edge `-0.1117` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-3.9635` n `119` status `ready` deltaP `0.7366` edge `-0.2057` maxDD `-17.9215`
- `market_context_high->fx_24h` score `-4.004` n `108` status `ready` deltaP `-3.125` edge `-0.0184` maxDD `-4.8882`
- `market_context_high->equity_1h` score `-4.1955` n `131` status `ready` deltaP `-11.6081` edge `-0.0758` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.2872` n `131` status `ready` deltaP `-8.734` edge `-0.1156` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.3421` n `131` status `ready` deltaP `-9.6471` edge `-0.1413` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.2619` n `119` status `ready` deltaP `-4.0864` edge `-0.2265` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.0022` n `108` status `ready` deltaP `-15.3935` edge `-0.3921` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.7986` n `108` status `ready` deltaP `-26.794` edge `-1.5628` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
