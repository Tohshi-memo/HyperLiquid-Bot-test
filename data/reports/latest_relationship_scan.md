# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T04:52:25.576655+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6578`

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

- `market_context_high->unknown_4h` score `494.4432` n `95` status `ready` deltaP `2.6059` edge `41.1929` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `17.5108` n `95` status `ready` deltaP `27.5896` edge `2.6045` maxDD `-32.4766`
- `market_context_high->equity_24h` score `12.5684` n `95` status `ready` deltaP `22.352` edge `0.918` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `7.7353` n `95` status `ready` deltaP `27.6251` edge `1.0574` maxDD `-12.6554`
- `market_context_high->commodity_24h` score `6.3695` n `95` status `ready` deltaP `41.3615` edge `0.3474` maxDD `-3.3879`
- `market_context_high->crypto_alt_24h` score `3.8671` n `95` status `ready` deltaP `22.6845` edge `1.5305` maxDD `-82.542`
- `market_context_high->index_24h` score `3.6039` n `95` status `ready` deltaP `26.3889` edge `0.1244` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `2.8293` n `95` status `ready` deltaP `14.0212` edge `0.7213` maxDD `-24.8303`
- `market_context_high->fx_1h` score `0.6092` n `95` status `ready` deltaP `11.642` edge `0.0015` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.4679` n `95` status `ready` deltaP `4.5588` edge `0.1825` maxDD `-9.5656`
- `market_context_high->equity_4h` score `0.3536` n `95` status `ready` deltaP `6.0077` edge `0.1751` maxDD `-4.2518`
- `market_context_high->crypto_alt_1h` score `-0.2372` n `95` status `ready` deltaP `0.1985` edge `0.1314` maxDD `-9.384`
- `market_context_high->commodity_1h` score `-0.2377` n `95` status `ready` deltaP `3.67` edge `0.0012` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3443` n `95` status `ready` deltaP `14.4701` edge `0.0391` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.3624` n `95` status `ready` deltaP `6.3045` edge `-0.0017` maxDD `-1.3089`
- `market_context_high->commodity_4h` score `-0.4151` n `95` status `ready` deltaP `0.5328` edge `0.0506` maxDD `-1.0997`
- `market_context_high->index_1h` score `-0.4863` n `95` status `ready` deltaP `-2.6174` edge `0.0008` maxDD `-0.3223`
- `market_context_high->equity_1h` score `-0.787` n `95` status `ready` deltaP `-1.8547` edge `-0.0035` maxDD `-3.1358`
- `market_context_high->index_4h` score `-0.9238` n `95` status `ready` deltaP `-5.7382` edge `0.0255` maxDD `-0.4545`
- `market_context_high->metal_1h` score `-1.5826` n `95` status `ready` deltaP `-8.1847` edge `-0.0148` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
