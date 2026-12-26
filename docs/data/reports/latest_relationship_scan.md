# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T05:07:31.942580+00:00`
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

- `news_risk_high->unknown_1h` score `5.0222` n `58` status `ready` deltaP `0.4233` edge `0.4433` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `1.1725` n `58` status `ready` deltaP `18.1396` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->crypto_alt_4h` score `1.0727` n `52` status `ready` deltaP `15.8419` edge `0.1303` maxDD `-5.5379`
- `news_risk_high->fx_4h` score `0.8817` n `52` status `ready` deltaP `25.0` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.8097` n `58` status `ready` deltaP `8.9201` edge `0.06` maxDD `-1.4929`
- `news_risk_high->metal_4h` score `0.311` n `52` status `ready` deltaP `12.4883` edge `-0.0015` maxDD `-0.3506`
- `market_context_high->metal_24h` score `0.2131` n `139` status `ready` deltaP `10.283` edge `0.057` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1248` n `58` status `ready` deltaP `6.3752` edge `-0.0029` maxDD `-0.221`
- `news_risk_high->commodity_4h` score `-0.1648` n `52` status `ready` deltaP `5.8513` edge `0.0109` maxDD `-1.0164`
- `market_context_high->metal_1h` score `-0.2925` n `139` status `ready` deltaP `5.3085` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4203` n `139` status `ready` deltaP `2.6343` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4329` n `139` status `ready` deltaP `10.1569` edge `0.0289` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5383` n `139` status `ready` deltaP `1.2579` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5764` n `139` status `ready` deltaP `8.8535` edge `-0.002` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.8649` n `139` status `ready` deltaP `-1.7986` edge `0.0088` maxDD `-0.9491`
- `news_risk_high->crypto_major_1h` score `-0.9464` n `58` status `ready` deltaP `0.2271` edge `-0.0262` maxDD `-5.0651`
- `market_context_high->metal_4h` score `-0.9559` n `139` status `ready` deltaP `0.3411` edge `0.0085` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0473` n `139` status `ready` deltaP `-2.6139` edge `-0.0103` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2279` n `58` status `ready` deltaP `-10.7991` edge `-0.0028` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.3969` n `139` status `ready` deltaP `6.0152` edge `0.3105` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
