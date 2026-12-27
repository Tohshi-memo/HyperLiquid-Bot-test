# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T23:37:34.788899+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12324`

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

- `news_risk_high->unknown_24h` score `817.566` n `74` status `ready` deltaP `2.4306` edge `68.1143` maxDD `0.0`
- `risk_on_high->unknown_4h` score `416.945` n `34` status `ready` deltaP `11.4329` edge `34.6692` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `416.945` n `34` status `ready` deltaP `11.4329` edge `34.6692` maxDD `0.0`
- `market_context_high->unknown_24h` score `175.7916` n `80` status `ready` deltaP `1.1806` edge `14.6458` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `139.5827` n `160` status `ready` deltaP `5.8079` edge `11.6021` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `13.8825` n `46` status `ready` deltaP `4.6212` edge `1.1489` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `13.8825` n `46` status `ready` deltaP `4.6212` edge `1.1489` maxDD `-1.1601`
- `market_context_high->equity_24h` score `6.0775` n `80` status `ready` deltaP `31.8056` edge `0.5362` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `4.5942` n `80` status `ready` deltaP `15.9028` edge `0.3278` maxDD `-2.0777`
- `market_context_high->crypto_alt_24h` score `4.2935` n `80` status `ready` deltaP `13.9931` edge `0.4134` maxDD `-7.5784`
- `news_risk_high->unknown_1h` score `3.3518` n `74` status `ready` deltaP `-3.9569` edge `0.3333` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.9806` n `80` status `ready` deltaP `36.8403` edge `0.0433` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.868` n `80` status `ready` deltaP `19.375` edge `0.1005` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.043` n `74` status `ready` deltaP `19.1002` edge `0.0028` maxDD `-0.4576`
- `market_context_high->equity_4h` score `1.001` n `160` status `ready` deltaP `13.3384` edge `0.1028` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.8615` n `74` status `ready` deltaP `22.2128` edge `-0.0352` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7149` n `74` status `ready` deltaP `17.1308` edge `0.0033` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6605` n `74` status `ready` deltaP `11.8587` edge `0.0018` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.5519` n `160` status `ready` deltaP `14.5732` edge `0.0155` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.5411` n `160` status `ready` deltaP `11.814` edge `0.013` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
