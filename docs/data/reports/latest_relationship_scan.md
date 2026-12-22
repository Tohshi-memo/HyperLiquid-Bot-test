# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T04:37:35.399360+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8406`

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

- `market_context_high->metal_24h` score `-0.0156` n `103` status `ready` deltaP `7.1147` edge `0.0424` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2593` n `109` status `ready` deltaP `9.9519` edge `0.013` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.4197` n `109` status `ready` deltaP `-1.3569` edge `0.0017` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4784` n `109` status `ready` deltaP `0.927` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.561` n `109` status `ready` deltaP `0.7773` edge `-0.0018` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8908` n `109` status `ready` deltaP `-8.5082` edge `-0.0066` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0601` n `109` status `ready` deltaP `-0.6084` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5008` n `109` status `ready` deltaP `-11.9057` edge `-0.0093` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.8849` n `103` status `ready` deltaP `-3.1031` edge `-0.1211` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8862` n `109` status `ready` deltaP `-4.2781` edge `-0.0784` maxDD `-6.792`
- `market_context_high->equity_1h` score `-3.4382` n `109` status `ready` deltaP `-15.003` edge `-0.0738` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.5606` n `109` status `ready` deltaP `-7.1609` edge `-0.0956` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5925` n `103` status `ready` deltaP `2.0041` edge `-0.0102` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.6809` n `109` status `ready` deltaP `-17.5598` edge `-0.158` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.3261` n `109` status `ready` deltaP `-4.5802` edge `-0.2164` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.6664` n `103` status `ready` deltaP `-21.698` edge `-0.0921` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.7146` n `109` status `ready` deltaP `-0.7496` edge `-0.2127` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.2492` n `103` status `ready` deltaP `-23.9212` edge `-1.3355` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.4856` n `103` status `ready` deltaP `-33.394` edge `-1.1164` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
