# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T10:52:37.079845+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11542`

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

- `news_risk_high->unknown_24h` score `999.5765` n `69` status `ready` deltaP `6.7708` edge `83.2529` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.8757` n `113` status `ready` deltaP `3.9256` edge `4.7224` maxDD `-0.3812`
- `market_context_high->crypto_major_24h` score `8.8856` n `53` status `ready` deltaP `16.1425` edge `0.8227` maxDD `-11.8547`
- `market_context_high->equity_24h` score `7.2727` n `53` status `ready` deltaP `32.105` edge `0.6338` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `6.8777` n `53` status `ready` deltaP `26.4675` edge `0.9827` maxDD `-18.8579`
- `news_risk_high->unknown_1h` score `4.1991` n `74` status `ready` deltaP `-4.2563` edge `0.4059` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.8317` n `53` status `ready` deltaP `34.3029` edge `0.0478` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.4041` n `113` status `ready` deltaP `23.0318` edge `0.1551` maxDD `-5.9976`
- `market_context_high->metal_24h` score `2.0745` n `53` status `ready` deltaP `18.18` edge `0.1457` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.6976` n `69` status `ready` deltaP `29.6648` edge `-0.0152` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7391` n `74` status `ready` deltaP `17.2833` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.6982` n `113` status `ready` deltaP `9.6266` edge `0.122` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6018` n `74` status `ready` deltaP `11.1102` edge `0.0019` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5464` n `113` status `ready` deltaP `11.4302` edge `0.016` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4586` n `113` status `ready` deltaP `12.1667` edge `0.0196` maxDD `-2.3332`
- `market_context_high->fx_24h` score `0.3523` n `53` status `ready` deltaP `15.3433` edge `0.0143` maxDD `-1.0474`
- `market_context_high->index_1h` score `0.3154` n `125` status `ready` deltaP `14.3509` edge `0.0022` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
