# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T10:22:52.783042+00:00`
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

- `market_context_high->metal_24h` score `0.2544` n `103` status `ready` deltaP `8.33` edge `0.0568` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4185` n `109` status `ready` deltaP `1.6755` edge `-0.003` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5065` n `109` status `ready` deltaP `1.5258` edge `0.0002` maxDD `-0.6911`
- `market_context_high->commodity_1h` score `-0.5194` n `109` status `ready` deltaP `-2.7042` edge `-0.0021` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.6054` n `109` status `ready` deltaP `7.6653` edge `-0.0006` maxDD `-0.4094`
- `market_context_high->index_1h` score `-0.7732` n `109` status `ready` deltaP `-6.4124` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8976` n `109` status `ready` deltaP `1.5258` edge `0.0005` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3029` n `109` status `ready` deltaP `2.9118` edge `-0.0007` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3673` n `109` status `ready` deltaP `-9.9239` edge `-0.0054` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8464` n `109` status `ready` deltaP `-4.1284` edge `-0.0743` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.2795` n `103` status `ready` deltaP `-6.4017` edge `-0.1497` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.1853` n `109` status `ready` deltaP `-13.3563` edge `-0.0637` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.2417` n `109` status `ready` deltaP `-15.5781` edge `-0.1149` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.5222` n `109` status `ready` deltaP `-7.3106` edge `-0.0914` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5757` n `103` status `ready` deltaP `2.0041` edge `-0.0088` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.9779` n `109` status `ready` deltaP `-3.2082` edge `-0.1809` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5105` n `103` status `ready` deltaP `-20.83` edge `-0.0849` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.017` n `109` status `ready` deltaP `0.4699` edge `-0.1627` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.6745` n `103` status `ready` deltaP `-29.401` edge `-0.9921` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0166` n `103` status `ready` deltaP `-19.9282` edge `-1.2041` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
