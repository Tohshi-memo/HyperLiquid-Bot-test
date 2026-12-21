# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T02:52:31.896361+00:00`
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

- `market_context_high->commodity_24h` score `0.101` n `72` status `ready` deltaP `15.1914` edge `-0.0077` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0795` n `103` status `ready` deltaP `12.8208` edge `0.0221` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2771` n `103` status `ready` deltaP `0.7078` edge `0.0057` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6042` n `103` status `ready` deltaP `0.0363` edge `-0.0024` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7434` n `103` status `ready` deltaP `-2.2048` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9056` n `103` status `ready` deltaP `2.2772` edge `-0.004` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.3639` n `72` status `ready` deltaP `-6.1529` edge `0.0185` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.389` n `103` status `ready` deltaP `-6.0041` edge `-0.0123` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4125` n `103` status `ready` deltaP `-10.6116` edge `-0.0066` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.4815` n `103` status `ready` deltaP `-9.9718` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6373` n `103` status `ready` deltaP `-2.6496` edge `-0.0624` maxDD `-6.388`
- `market_context_high->fx_24h` score `-1.9323` n `72` status `ready` deltaP `-0.9715` edge `-0.0277` maxDD `-1.8143`
- `market_context_high->crypto_major_1h` score `-2.6944` n `103` status `ready` deltaP `-3.6975` edge `-0.0693` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2495` n `103` status `ready` deltaP `-13.787` edge `-0.0671` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.3002` n `72` status `ready` deltaP `-31.6494` edge `-0.06` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.5185` n `103` status `ready` deltaP `-17.0826` edge `-0.1325` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0615` n `103` status `ready` deltaP `-5.4159` edge `-0.1769` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.0871` n `103` status `ready` deltaP `-0.5408` edge `-0.1618` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-13.558` n `72` status `ready` deltaP `-14.5078` edge `-0.9458` maxDD `-47.3216`
- `market_context_high->equity_24h` score `-15.1709` n `72` status `ready` deltaP `-44.8043` edge `-1.0895` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
