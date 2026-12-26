# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T02:22:29.000633+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `11.4968` n `53` status `ready` deltaP `-0.6044` edge `0.9897` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `3.8169` n `41` status `ready` deltaP `23.4756` edge `0.2394` maxDD `-3.8931`
- `news_risk_high->crypto_alt_4h` score `3.4048` n `41` status `ready` deltaP `20.2744` edge `0.221` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.677` n `41` status `ready` deltaP `24.5427` edge `0.0061` maxDD `-0.0639`
- `news_risk_high->crypto_alt_1h` score `1.4716` n `53` status `ready` deltaP `13.5521` edge `0.0827` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `1.4017` n `41` status `ready` deltaP `18.75` edge `0.0292` maxDD `-0.3245`
- `news_risk_high->fx_1h` score `0.9564` n `53` status `ready` deltaP `15.4982` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5808` n `41` status `ready` deltaP `19.6647` edge `0.0013` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3756` n `139` status `ready` deltaP `12.1043` edge `0.0584` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.2894` n `53` status `ready` deltaP `9.4199` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `-0.0561` n `53` status `ready` deltaP `4.508` edge `0.0281` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3252` n `139` status `ready` deltaP `4.7097` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_24h` score `-0.4412` n `139` status `ready` deltaP `10.057` edge `0.0285` maxDD `-1.5022`
- `market_context_high->index_1h` score `-0.4444` n `139` status `ready` deltaP `2.1852` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5725` n `139` status `ready` deltaP `8.8535` edge `-0.0015` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9228` n `139` status `ready` deltaP `-2.8657` edge `0.0085` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9908` n `139` status `ready` deltaP `-0.2687` edge `0.0081` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0527` n `139` status `ready` deltaP `-2.7636` edge `-0.01` maxDD `-2.19`
- `market_context_high->equity_24h` score `-1.4013` n `139` status `ready` deltaP `6.097` edge `0.3094` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
