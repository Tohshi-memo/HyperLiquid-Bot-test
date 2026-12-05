# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T22:37:33.827478+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3999`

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

- `market_context_high->unknown_4h` score `978.9299` n `51` status `ready` deltaP `3.6585` edge `81.5531` maxDD `0.0`
- `market_context_high->unknown_1h` score `221.2371` n `51` status `ready` deltaP `3.4137` edge `18.4223` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.648` n `51` status `ready` deltaP `68.75` edge `5.179` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.3095` n `51` status `ready` deltaP `65.7986` edge `4.5038` maxDD `0.0`
- `market_context_high->equity_24h` score `27.892` n `51` status `ready` deltaP `38.1944` edge `2.0697` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6525` n `51` status `ready` deltaP `51.0193` edge `1.7729` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.5325` n `51` status `ready` deltaP `46.4252` edge `1.376` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.8409` n `51` status `ready` deltaP `34.5559` edge `0.4509` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1933` n `51` status `ready` deltaP `41.5748` edge `0.6092` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.9976` n `51` status `ready` deltaP `38.7153` edge `0.2417` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.0711` n `30` status `ready` deltaP `35.4878` edge `0.0293` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `1.9574` n `51` status `ready` deltaP `10.89` edge `0.2987` maxDD `-6.9613`
- `news_risk_high->crypto_major_1h` score `1.9502` n `39` status `ready` deltaP `7.2701` edge `0.2358` maxDD `-7.7401`
- `market_context_high->index_4h` score `1.901` n `51` status `ready` deltaP `19.1535` edge `0.0584` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.4745` n `51` status `ready` deltaP `7.5819` edge `0.235` maxDD `-5.387`
- `news_risk_high->crypto_alt_4h` score `1.335` n `30` status `ready` deltaP `10.935` edge `0.3383` maxDD `-14.8704`
- `market_context_high->commodity_4h` score `0.5614` n `51` status `ready` deltaP `6.8149` edge `0.0776` maxDD `-1.0997`
- `news_risk_high->metal_1h` score `0.5375` n `39` status `ready` deltaP `10.3409` edge `0.0023` maxDD `-0.116`
- `news_risk_high->crypto_alt_1h` score `0.3816` n `39` status `ready` deltaP `-4.3337` edge `0.1908` maxDD `-6.039`
- `market_context_high->fx_1h` score `0.312` n `51` status `ready` deltaP `8.031` edge `0.0008` maxDD `-0.2674`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
