# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T12:37:33.168160+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8472`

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

- `market_context_high->commodity_1h` score `-0.2249` n `100` status `ready` deltaP `1.503` edge `0.0071` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.2973` n `95` status `ready` deltaP `6.9657` edge `0.0164` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6046` n `100` status `ready` deltaP `-0.5988` edge `-0.0037` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8514` n `95` status `ready` deltaP `3.1836` edge `-0.0031` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9313` n `100` status `ready` deltaP `0.1497` edge `-0.0033` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.336` n `100` status `ready` deltaP `-1.8503` edge `-0.0566` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3772` n `95` status `ready` deltaP `-10.3337` edge `-0.005` maxDD `-0.5476`
- `market_context_high->index_1h` score `-1.5933` n `100` status `ready` deltaP `-11.3473` edge `-0.0065` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.2109` n `95` status `ready` deltaP `-7.6043` edge `-0.0078` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5452` n `100` status `ready` deltaP `-2.7485` edge `-0.0632` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.243` n `100` status `ready` deltaP `-14.4431` edge `-0.0654` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3661` n `95` status `ready` deltaP `-17.2593` edge `-0.116` maxDD `-8.0393`
- `market_context_high->crypto_alt_4h` score `-4.2064` n `95` status `ready` deltaP `-6.1088` edge `-0.2119` maxDD `-16.9322`
- `market_context_high->crypto_major_4h` score `-6.7614` n `95` status `ready` deltaP `-1.4699` edge `-0.2118` maxDD `-20.6814`
- `market_context_high->unknown_1h` score `-55.1522` n `100` status `ready` deltaP `4.8563` edge `-4.6155` maxDD `-0.3649`
- `market_context_high->unknown_4h` score `-161.1898` n `95` status `ready` deltaP `-13.2862` edge `-13.2697` maxDD `-2.2702`
- `news_risk_high->unknown_4h` score `257.7895` n `26` status `thin_sample` deltaP `10.6004` edge `24.724` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `40.9555` n `15` status `thin_sample` deltaP `-7.6041` edge `6.8913` maxDD `-0.5082`
- `market_context_high->equity_24h` score `8.173` n `15` status `thin_sample` deltaP `21.0417` edge `1.2435` maxDD `-1.0626`
- `market_context_high->crypto_alt_24h` score `3.4749` n `15` status `thin_sample` deltaP `22.5347` edge `0.7819` maxDD `-2.6248`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
