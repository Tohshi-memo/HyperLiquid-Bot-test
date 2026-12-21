# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T16:52:33.016930+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8982`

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

- `market_context_high->commodity_1h` score `-0.2888` n `103` status `ready` deltaP `0.7078` edge `0.0042` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3137` n `103` status `ready` deltaP `9.392` edge `0.0122` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-0.5996` n `103` status `ready` deltaP `0.3357` edge `-0.0038` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7661` n `103` status `ready` deltaP `-2.5042` edge `-0.0041` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9486` n `103` status `ready` deltaP `1.5851` edge `-0.0049` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.995` n `100` status `ready` deltaP `0.9775` edge `0.0017` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.3225` n `100` status `ready` deltaP `2.3869` edge `-0.0856` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.342` n `103` status `ready` deltaP `-4.5613` edge `-0.0159` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.5162` n `103` status `ready` deltaP `-10.4209` edge `-0.006` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.5166` n `103` status `ready` deltaP `-1.452` edge `-0.0549` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5654` n `103` status `ready` deltaP `-13.2829` edge `-0.0084` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.6212` n `103` status `ready` deltaP `-3.3981` edge `-0.0652` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.1146` n `103` status `ready` deltaP `-12.9702` edge `-0.0628` maxDD `-3.4892`
- `market_context_high->equity_4h` score `-3.6083` n `103` status `ready` deltaP `-18.2335` edge `-0.1442` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-3.9221` n `103` status `ready` deltaP `-4.73` edge `-0.1636` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.1932` n `100` status `ready` deltaP `-4.133` edge `-0.0354` maxDD `-5.252`
- `market_context_high->index_24h` score `-4.2513` n `100` status `ready` deltaP `-19.285` edge `-0.0736` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.7134` n `103` status `ready` deltaP `1.0552` edge `-0.1413` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.3464` n `100` status `ready` deltaP `-30.8843` edge `-1.0382` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.633` n `100` status `ready` deltaP `-23.8411` edge `-1.3656` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
