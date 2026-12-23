# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T11:52:38.430415+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->metal_24h` score `-0.2351` n `105` status `ready` deltaP `6.994` edge `0.0227` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.2593` n `119` status `ready` deltaP `3.2066` edge `-0.001` maxDD `-0.3588`
- `market_context_high->commodity_1h` score `-0.7189` n `119` status `ready` deltaP `-4.4143` edge `-0.0072` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8101` n `119` status `ready` deltaP `3.3281` edge `-0.0143` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.8198` n `119` status `ready` deltaP `3.5547` edge `0.0015` maxDD `-0.7573`
- `market_context_high->metal_1h` score `-1.4051` n `119` status `ready` deltaP `-3.9551` edge `-0.0091` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.683` n `119` status `ready` deltaP `-14.0808` edge `-0.0142` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9309` n `119` status `ready` deltaP `-11.7936` edge `-0.0117` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.635` n `105` status `ready` deltaP `-2.6736` edge `-0.1019` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.6647` n `119` status `ready` deltaP `-7.139` edge `-0.032` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.7418` n `105` status `ready` deltaP `-16.1707` edge `-0.0519` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.8831` n `105` status `ready` deltaP `-2.0932` edge `-0.0152` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.2218` n `119` status `ready` deltaP `-17.5984` edge `-0.1623` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.6178` n `119` status `ready` deltaP `-2.5466` edge `-0.2677` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.0949` n `119` status `ready` deltaP `-17.5162` edge `-0.1124` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.4636` n `119` status `ready` deltaP `-10.5621` edge `-0.1373` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.7774` n `119` status `ready` deltaP `-12.7837` edge `-0.1706` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.8218` n `119` status `ready` deltaP `-6.5293` edge `-0.2569` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-14.6372` n `105` status `ready` deltaP `-17.5496` edge `-0.568` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-40.2897` n `105` status `ready` deltaP `-29.0427` edge `-1.7554` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
